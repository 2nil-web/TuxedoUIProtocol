# TuxedoUI protocol — versión 1

> JSON based protocol for a responsive UI

**Estado:** especificación normativa · **Versión:** TuxedoUI protocol versión 1.

Las palabras clave **DEBE**, **NO DEBE**, **DEBERÍA** y **PUEDE** deben interpretarse según RFC 2119.

[English](PROTOCOL.md) · [Français](PROTOCOL.fr.md) · **Español**

---

## 0. Alcance y vocabulario

TuxedoUI protocol describe cómo un **solicitante** (un cliente, un proceso del lado del servidor o una aplicación) envía un *documento* a un **motor Tuxedo**, cómo el motor convierte el documento en una pantalla responsive y cómo los mensajes resultantes se devuelven al solicitante.

| Término | Significado |
|---|---|
| **Solicitante** | La parte que envía documentos y recibe mensajes del motor. PUEDE ser un cliente, un proceso del lado del servidor o cualquier aplicación. |
| **Motor Tuxedo** | El runtime que analiza, valida, maqueta, renderiza y despacha eventos. |
| **Documento / pantalla** | Un objeto JSON que describe una pantalla. Una sesión puede contener varias pantallas. |
| **Widget** | Un elemento visual (`text`, `button`, `input`, `grid`, …). Los contenedores tienen hijos. |
| **Manejador (handler)** | Texto interpretado por un alojamiento de lenguaje cuando ocurre un evento. |
| **Evento** | Una ocurrencia de usuario o del ciclo de vida (`click`, `change`, `mount`, `resize`, …). |
| **Viewport** | El área disponible, expresada en píxeles independientes de densidad (dp) o píxeles CSS. |
| **Punto de ruptura** | Un rango con nombre del viewport: `xs`, `sm`, `md`, `lg`, `xl`. |

El protocolo es independiente del transporte. Los documentos y las respuestas PUEDEN transportarse mediante sesiones SSH, archivos, tuberías, flujos HTTP/WebSocket, canales en memoria o cualquier otro canal fiable que preserve el encuadre elegido. El protocolo no impone un transporte concreto.

---

## 1. Transporte y encuadre

Los transportes y encuadres descritos en esta sección se proporcionan solo a modo ilustrativo y no son exhaustivos. Un implementador PUEDE especificar otro transporte u otro encuadre, siempre que documente su funcionamiento y conserve los formatos de documento y respuesta que declare.

### 1.1 Encuadre de un flujo de terminal (opcional)

Cuando el canal de ida es un flujo de bytes de terminal, un solicitante PUEDE codificar un documento en un bloque OSC. OSC (Operating System Command) es una secuencia de control de terminal general; el código `7770` es un identificador específico de esta aplicación elegido para este enlace opcional, no un formato propio de un producto. Otros transportes PUEDEN transportar directamente el objeto documento, y las implementaciones PUEDEN definir otros enlaces siempre que conserven los formatos de documento y respuesta que declaren.

El motor elimina estos bloques del flujo; todo lo demás sigue siendo texto de terminal ordinario (incluidos los colores ANSI).

```text
ESC ] 7770 ; <payload> BEL          ESC = 0x1B, BEL = 0x07
ESC ] 7770 ; <payload> ESC \        también se acepta el terminador « ST »
```

- `<payload>` DEBE ser un objeto UTF-8 codificado en JSON estricto, o en JSON5/HJSON cuando esté explícitamente habilitado o negociado para ese canal. NO DEBE contener `BEL` ni `ESC` sin escapar; en JSON se escriben `\u0007` y `\u001b`. Los saltos de línea internos DEBEN escribirse `\n`.
- Un bloque de más de **1 MiB** se ignora y se informa como diagnóstico.
- El flujo puede dividirse en cualquier punto entre dos lecturas; el motor DEBE reensamblar los fragmentos.
- Un terminal ordinario ignora la secuencia OSC, por lo que un solicitante que emite bloques sigue siendo utilizable en un shell clásico.
- Los datos de documento inválidos nunca se descartan en silencio: el motor muestra un diagnóstico con la causa y el comienzo del texto defectuoso.

### 1.2 Modo archivo

Un documento PUEDE guardarse en un archivo `.tuxedo.json`, `.tuxedo.json5` o `.tuxedo.hjson`. El archivo contiene directamente el objeto documento, sin envoltorio OSC. Al cargarlo, el motor se comporta como si hubiera llegado un bloque `replace` y despacha un evento `mount`.

### 1.3 Formatos de datos

- **El JSON estricto es el formato de datos base y el valor predeterminado, tanto para documentos como para respuestas.** JSON5 y HJSON PUEDEN aceptarse como entrada cuando estén explícitamente habilitados para el canal, el archivo o la implementación.
- JSON5 permite comentarios, comas finales, claves sin comillas, comillas simples, números hexadecimales / con signo / con punto inicial, `Infinity`, `NaN` y escapes extendidos. No se aceptan escapes ES6 `\u{...}`. HJSON permite comentarios, claves sin comillas, comas opcionales y comillas flexibles. Una implementación DEBE documentar el dialecto habilitado.
- En el encuadre de un flujo de terminal, los comentarios y las cadenas NO DEBEN contener `BEL` ni `ESC` sin escapar: esos bytes terminan el bloque antes del análisis.
- Una implementación PUEDE elegir otro formato de respuesta, por ejemplo JSON5, HJSON o un formato definido por la implementación. En ese caso DEBE anunciarlo explícitamente en su respuesta `hello` mediante el campo `replyFormat`, y DEBE implementarlo de forma coherente para el idioma, el transporte y el encuadre que utilice. El formato anunciado se aplica a todos los mensajes de respuesta de esa implementación; si no se declara ningún formato, se aplica JSON estricto.

---

## 2. El documento

```json
{
  "v": 1,
  "spec": "tuxedo-ui/1",
  "id": "panel",
  "title": "Panel de control",
  "mode": "replace",
  "reset": false,
  "layout": { "type": "grid", "columns": { "xs": 1, "md": 2 }, "gap": "md" },
  "theme": { "accent": "#2b7a45", "radius": "md" },
  "state": { "count": 0 },
  "widgets": [],
  "on": {},
  "scripts": {}
}
```

### 2.1 Campos de primer nivel

| Campo | Valor por defecto | Función |
|---|---|---|
| `v` | `1` | Versión del protocolo (informativa en v1). |
| `spec` | `"tuxedo-ui/1"` | Identificador explícito de la especificación, opcional. |
| `id` | `"main"` | Identificador de la pantalla. Reutilizar un `id` actualiza esa pantalla. |
| `title` | — | Título de la tarjeta. **Si se omite: se conserva el título actual.** `null`: lo elimina. |
| `icon` | — | Icono de la tarjeta (URI de datos PNG/SVG o SVG en bruto). Si se omite: se conserva; `null`: se elimina. |
| `mode` | `"replace"` | `replace`, `append`, `clear`, `update` (véase §2.2). |
| `reset` | `false` | `true`: olvida los valores ya introducidos en esta pantalla. |
| `layout` | flujo implícito | Descripción responsive de la maquetación (§3). |
| `theme` | valor de la plataforma | Tokens de estilo: `accent`, `radius`, `spacing`, `density`. |
| `state` | `{}` | Estado inicial de sesión; se fusiona, no se reemplaza, en las actualizaciones. |
| `widgets` | — | Lista ordenada de widgets (§4). Un bloque sin `widgets` no crea pantalla. |
| `on` | `{}` | Manejadores de eventos asociados a la pantalla (§5). |
| `scripts` | `{}` | Fuentes de scripts reutilizables indexadas por idioma (§5.4). |
| `ping` | `false` | `true`: el motor responde con `hello` (§7). |
| `exit` | — | `"session"`/`true` cierra la sesión; `"app"` también cierra el anfitrión. |
| `meta` | — | Metadatos propios de la aplicación, ignorados por el motor. |

### 2.2 Semántica de actualización

- Las pantallas aparecen en orden de primera aparición. Crear una pantalla nueva desplaza la vista hacia ella; actualizar una existente no mueve la vista. Un bloque sin `widgets` no crea pantalla; para cambiar un título sin contenido, envía `{"id":"x","title":null,"mode":"append","widgets":[]}`.
- Los valores introducidos se conservan entre actualizaciones de la misma pantalla mientras los `id` de los widgets sigan siendo estables. `mode: "clear"` o `reset: true` los borra.
- `mode: "replace"` reemplaza la lista de widgets. `append` añade al final. `clear` elimina la pantalla. `update` parchea los widgets existentes **por `id`** sin cambiar su orden; los `id` desconocidos se añaden al final.
- Un widget usado directamente como raíz del documento se acepta como pantalla de un solo widget. En ese caso el `id` del documento es el identificador de la pantalla, por lo que un widget que necesite su propio `id` DEBERÍA colocarse dentro de `widgets`.
- Los widgets desconocidos se muestran en gris como «(widget desconocido: …)» y los campos desconocidos se ignoran. Esto permite añadidos compatibles hacia adelante.

### 2.3 Iconos

El campo `icon` de una pantalla o botón adopta una de estas formas:

| Forma | Ejemplo |
|---|---|
| PNG en base64 | `data:image/png;base64,iVBORw0KGgo…` |
| SVG en base64 | `data:image/svg+xml;base64,PHN2ZyB4bWxucz0i…` |
| SVG en bruto | `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">…</svg>` |

Los iconos se dibujan en un cuadrado (20 dp en un botón, 32 dp en un título o diálogo de confirmación), conservando la proporción. Un SVG necesita un `viewBox` o `width`/`height`. El tamaño máximo es de 200 000 caracteres; se rechazan PNG de más de 4 megapíxeles. Un icono inválido se ignora sin error. Los scripts SVG y los recursos externos NO DEBEN ejecutarse ni cargarse.

---

## 3. Maquetación responsive

La maquetación es declarativa: el servidor describe la intención y el motor elige la disposición concreta según el viewport actual.

### 3.1 Puntos de ruptura

| Nombre | Ancho mínimo | Objetivo típico |
|---|---|---|
| `xs` | 0 dp | móvil, vertical |
| `sm` | 480 dp | móvil, horizontal / tableta pequeña |
| `md` | 768 dp | tableta |
| `lg` | 1024 dp | escritorio pequeño |
| `xl` | 1280 dp | escritorio / TV |

Cualquier valor numérico o indexado por punto de ruptura en `layout` PUEDE proporcionarse como un mapa, por ejemplo `"columns": { "xs": 1, "md": 2, "lg": 3 }`.

### 3.2 Objeto `layout`

| Campo | Tipo | Significado |
|---|---|---|
| `type` | `flow`, `stack`, `row`, `grid`, `tabs` | Disposición raíz. Valor por defecto `flow`. |
| `columns` | número o mapa por punto de ruptura | Número de columnas de la rejilla. Valor por defecto `1`. |
| `gap` | `xs`, `sm`, `md`, `lg` o número | Espacio entre hijos. Valor por defecto `sm`. |
| `align` | `start`, `center`, `end`, `stretch` | Alineación en el eje secundario. |
| `density` | `compact`, `normal`, `comfortable` | Escala de padding/tipografía. |
| `scroll` | `none`, `vertical`, `horizontal`, `auto` | Comportamiento del desbordamiento. |

### 3.3 Campos de maquetación comunes a los widgets

| Campo | Significado |
|---|---|
| `span` | Número de columnas ocupadas, o mapa por punto de ruptura (`{ "md": 2 }`). |
| `order` | Índice de reordenación, o mapa por punto de ruptura. Los valores menores van primero. |
| `show` | Punto de ruptura mínimo a partir del cual el widget es visible (`"md"` = md y superior). |
| `hide` | Punto de ruptura máximo hasta el cual el widget es visible. |
| `visible` | Booleano. Si es `false`, el widget se oculta independientemente del tamaño de pantalla. Por defecto `true`. |
| `grow` | `true` permite que el widget absorbe el espacio restante en una fila. |
| `class` | Tokens de estilo separados por espacios; los tokens desconocidos se ignoran. |

### 3.4 Contenedores

Los contenedores son widgets con un array `children`. Pueden anidarse.

| Tipo | Comportamiento |
|---|---|
| `row` | Coloca los hijos horizontalmente; pasa a la siguiente línea cuando hace falta. |
| `column` | Coloca los hijos verticalmente. |
| `grid` | Coloca los hijos en `columns` pistas; respeta `span`. |
| `tabs` | Muestra un solo hijo a la vez; `label` en cada hijo nombra la pestaña. |

Ejemplo:

```json
{
  "type": "grid",
  "columns": { "xs": 1, "md": 2 },
  "children": [
    { "type": "text", "text": "Izquierda", "span": { "md": 1 } },
    { "type": "button", "id": "go", "label": "Ir", "span": { "md": 1 } }
  ]
}
```

Cuando un cliente antiguo no admite un contenedor, sus hijos DEBERÍAN replicarse también en una lista `widgets` plana para mantener la compatibilidad de nivel A.

---

## 4. Widgets

Cada widget es un objeto con un campo `type`. Los campos comunes `id`, `span`, `order`, `show`, `hide`, `visible`, `grow`, `class` y `on` se aceptan en todos los widgets.

### `text`

```json
{ "type": "text", "id": "status", "text": "Listo", "style": "normal" }
```

`style` ∈ `normal`, `title`, `subtitle`, `muted`, `error`, `success`, `warning`, `code`. El texto PUEDE contener marcadores `{{state.clave}}` y `{{values.clave}}`; el motor los sustituye al renderizar.

### `divider`

```json
{ "type": "divider" }
```

### `table`

```json
{ "type": "table", "columns": ["Disco", "Tamaño"], "rows": [["sda", "1T"], ["sdb", 500]], "dense": false }
```

Las celdas se convierten a texto (`null` → vacío). En viewports estrechos la tabla se desplaza horizontalmente en lugar de reorganizar columnas.

### `kv`

```json
{ "type": "kv", "items": { "Kernel": "6.18", "Carga": "0.4" } }
{ "type": "kv", "items": [["Kernel", "6.18"], { "k": "Carga", "v": "0.4" }] }
```

### `button`

```json
{ "type": "button", "id": "reboot", "label": "Reiniciar", "style": "danger", "confirm": "¿Seguro?" }
{ "type": "button", "label": "Discos", "send": "lsblk", "newline": true }
```

| Campo | Valor por defecto | Función |
|---|---|---|
| `label` | `id` | Texto del botón. |
| `id` | `label` | Identificador devuelto con `click`. |
| `style` | `primary` | `primary`, `secondary`, `outline`, `danger`. |
| `send` | — | Si está presente, envía este texto exacto a la sesión y **no** emite `click`. |
| `newline` | `true` | Con `send`: añade un salto de línea final. |
| `confirm` | — | `true` o un mensaje; pide confirmación antes de actuar. |
| `icon` | — | Icono antes de la etiqueta y en el diálogo de confirmación. |

Los botones consecutivos se agrupan en la misma línea y pasan a la siguiente según sea necesario.

### `input`

```json
{ "type": "input", "id": "name", "label": "Nombre", "default": "x", "placeholder": "…", "kind": "text" }
```

`kind` ∈ `text`, `password`, `number`, `email`, `search`. `secret: true` se acepta como sinónimo de `password`; `numeric: true` como sinónimo de `number`. El valor se incluye en `values` en cada evento.

### `select`

```json
{ "type": "select", "id": "mode", "label": "Modo", "options": ["rápido", { "label": "Completo", "value": "full" }], "default": "rápido" }
```

Una opción es una cadena o `{label, value}`. Sin `default`, se selecciona la primera opción.

### `checkbox`

```json
{ "type": "checkbox", "id": "dry", "label": "Simulación", "default": true }
```

### `progress`

```json
{ "type": "progress", "label": "Copia", "value": 0.4, "text": "40 %" }
{ "type": "progress", "label": "Esperando" }
```

`value` de 0 a 1, o `percent` de 0 a 100. Sin valor, la barra es indeterminada. Para animarla, vuelve a emitir la pantalla con un parche `update`.

### `image`

```json
{ "type": "image", "src": "data:image/png;base64,…", "alt": "Estado", "width": 48 }
```

Por defecto solo se cargan URI de datos. Las URL externas requieren el permiso `net.media`.

---

## 5. Eventos y scripts

### 5.1 Catálogo de eventos

| Evento | Disparador | `event.value` |
|---|---|---|
| `mount` | Creación de la pantalla o del widget | `null` |
| `unmount` | Eliminación de la pantalla o del widget | `null` |
| `click` | Botón sin `send` | identificador del botón |
| `change` | Valor confirmado de `input`, `select`, `checkbox` | nuevo valor |
| `input` | Cada pulsación en un `input` | cadena actual |
| `focus` / `blur` | El campo gana / pierde el foco | `null` |
| `submit` | Enter pulsado en un contenedor de formulario | valores actuales |
| `resize` | El viewport cruza un punto de ruptura | nombre del punto de ruptura |
| `error` | Fallo de análisis, maquetación o manejador | objeto de diagnóstico |
| `<custom>` | Emitido por `ctx.emit` | definido por el manejador |

### 5.2 Declarar manejadores

Un objeto `on` asocia un nombre de evento a un manejador o a un array de manejadores. Un manejador es:

| Campo | Significado |
|---|---|
| `match` | Selector de `id` (`"#id"`) o `"*"` para cualquier destino. Valor por defecto `"*"`. |
| `lang` | Identificador de idioma: `js`, `groovy`, `beanshell`, `python`, `bash`. Valor por defecto `js`. |
| `code` | Código fuente en línea. |
| `call` | Nombre de una función declarada en `scripts[lang]`. Mutuamente excluyente con `code`. |
| `timeout` | Presupuesto en milisegundos; valor por defecto según idioma (§5.5). |
| `permissions` | Capacidades adicionales solicitadas por este manejador. |

`on` puede aparecer en un widget (gestiona los eventos de ese widget) o en el documento (recibe eventos propagados). Los manejadores se ejecutan en orden de declaración; los del widget pasan antes que los del documento.

```json
{
  "on": {
    "click": [
      { "match": "#inc", "lang": "js", "code": "ctx.state.n = (ctx.state.n || 0) + 1; ctx.update('counter', { text: 'n = ' + ctx.state.n });" },
      { "match": "#log", "lang": "python", "call": "log_click" }
    ],
    "mount": { "lang": "js", "code": "ctx.log('info', 'pantalla lista')" }
  },
  "scripts": {
    "python": "def log_click(ctx):\n    ctx.emit('audit', {'widget': ctx.event.widget})\n"
  }
}
```

### 5.3 API de contexto

Estos nombres están disponibles en todos los alojamientos de lenguaje (con la notación idiomática: `ctx.state` en JS/Groovy, `ctx['state']` en Python, `CTX_STATE` en Bash).

| Nombre | Descripción |
|---|---|
| `event.type` | Nombre del evento. |
| `event.screen` / `event.widget` | Identificadores de pantalla / widget. |
| `event.value` | Dato útil del evento. |
| `event.values` | Mapa de todos los valores identificados de la pantalla. |
| `event.breakpoint` | Punto de ruptura actual (`xs`…`xl`). |
| `event.time` | Marca de tiempo ISO-8601. |
| `ctx.state` | Objeto de estado de sesión mutable. |
| `ctx.values` | Atajo de `event.values`. |
| `ctx.language` | Identificador del idioma del manejador actual. |
| `ctx.setWidget(id, patch)` | Parchea un widget por su `id`. |
| `ctx.update(screenId, patch)` | Parchea una pantalla (los mismos campos que un bloque documento). |
| `ctx.render(screenId)` | Vuelve a renderizar una pantalla desde su documento almacenado. |
| `ctx.emit(name, data)` | Envía un evento personalizado al servidor. |
| `ctx.send(text, newline)` | Escribe texto en la entrada estándar. Requiere `transport.send`. |
| `ctx.log(level, message)` | Escribe un diagnóstico de depuración. |
| `ctx.preventDefault()` | Cancela la acción predeterminada del widget, incluido `send`. |
| `ctx.stopPropagation()` | Impide la propagación a los manejadores del documento. |

Valores de retorno de un manejador:

- `false` — equivalente a `preventDefault()`.
- objeto JSON — se fusiona como parche en la pantalla actual.
- cadena — se envía como una línea JSON estricta tras envolverla en `{"event":"script","data":…}`.
- cualquier otro valor — se ignora.

### 5.4 Registro de idiomas

El protocolo es programming language agnostic. El registro siguiente es ilustrativo: una implementación PUEDE admitir cualquier subconjunto del mismo, u otros idiomas, siempre que los anuncie en `hello`.

| Identificador | Estado | Alojamiento sugerido |
|---|---|---|
| `js` | opcional | Subconjunto ECMAScript 2020 (QuickJS / GraalJS / Rhino) |
| `groovy` | opcional | Groovy 4 con un `Binding` restringido |
| `beanshell` | opcional | BeanShell 2.x |
| `python` | opcional | Python 3.11+ con builtins restringidos |
| `bash` | opcional, solo si se activa | Bash 5 con entorno depurado |

Reglas:

- Un motor DEBE anunciar los identificadores admitidos en su respuesta `hello` (`languages`).
- Un manejador en un idioma no admitido DEBE ignorarse y notificarse como diagnóstico; NO DEBE romper el renderizado.
- Los motores DEBERÍAN restringir la API del alojamiento: sin acceso implícito a sistema de archivos, red, procesos ni reflexión salvo autorización explícita.
- Un documento PUEDE declarar permisos por defecto: `"permissions": ["transport.send"]`.

### 5.5 Entorno aislado y ciclo de vida

- Presupuesto de ejecución por defecto: 100 ms (`js`, `groovy`, `beanshell`, `python`), 500 ms (`bash`). Un motor PUEDE limitarlo a 1000 ms.
- Si se agota el tiempo, el motor cancela el manejador, emite un evento `error` y continúa renderizando.
- Los scripts se ejecutan después de la maquetación y antes del siguiente frame. Los manejadores DEBEN ser tolerantes con la idempotencia: no asumir una única ejecución para eventos `input`.
- Los manejadores `bash` NO DEBEN recibir el código del documento en una línea de comandos shell; usa vectores de argumentos sin entorno cuando sea posible.

---

## 6. Contrato del motor

Un motor conforme procesa cada bloque en este orden:

1. **Encuadrar** — extraer el documento del enlace de transporte elegido (bloque OSC de terminal, archivo, mensaje de flujo, …); aplicar el límite de 1 MiB cuando el enlace lo defina.
2. **Analizar** — JSON estricto, o JSON5/HJSON si está habilitado.
3. **Validar** — comprobar la forma del objeto; ignorar campos desconocidos; conservar diagnósticos.
4. **Normalizar** — resolver puntos de ruptura, valores por defecto y alias (`secret` → `kind: password`).
5. **Fusionar** — aplicar `mode`, `reset` y la fusión del estado.
6. **Maquetar** — calcular pistas, `span`, orden y visibilidad para el viewport actual.
7. **Enlazar** — conectar widgets con el estado y los valores.
8. **Renderizar** — producir el árbol de vista nativo de la plataforma.
9. **Despachar** — ejecutar los manejadores de `mount` y los eventos posteriores.
10. **Informar** — enviar los mensajes de resultado al solicitante en el formato de respuesta declarado en `hello` (JSON estricto por defecto).

Los niveles de conformidad se definen en [`README.es.md`](README.es.md). Los niveles son acumulativos: un motor que declara el nivel C DEBE cumplir también A y B.

---

## 7. Mensajes del motor al solicitante

Cada mensaje es **un objeto terminado en `\n`** en el canal de respuesta. El JSON estricto es el formato predeterminado; cuando se anuncia otro formato en `hello` mediante el campo `replyFormat`, todos los mensajes de respuesta DEBEN usar ese formato declarado. Cuando el canal de ida es una sesión de terminal, el motor escribe la respuesta en la entrada estándar, donde se lee como una línea tecleada en el teclado.

### `hello`

```json
{"event":"hello","app":"example-requester","protocol":1,"spec":"tuxedo-ui/1","engine":"example-engine/1.0","replyFormat":"json","languages":["js","python"],"viewport":{"width":360,"height":740,"breakpoint":"xs"}}
```

Los valores del ejemplo se proporcionan solo a modo ilustrativo. Este mensaje sirve para detectar el motor, negociar los idiomas de scripts y declarar el formato de las respuestas. Emite `{"v":1,"ping":true}` y espera `hello` unos segundos; sin respuesta, recurre a una interfaz de texto.

### `click`, `change`, `custom`

```json
{"event":"click","screen":"form","button":"submit","values":{"name":"copia","mode":"fast","dry":true},"viewport":{"breakpoint":"md"},"t":"2026-11-30T12:00:00Z"}
```

```json
{"event":"custom","screen":"form","widget":"*","name":"audit","data":{"widget":"save"},"values":{}}
```

`button` se conserva como alias del widget de destino en los eventos `click`; los demás eventos con destino usan `widget`. Un motor PUEDE incluir ambos campos cuando el destino tiene un `id`. `values` contiene el valor actual de cada `input` (cadena), `select` (valor de la opción) y `checkbox` (booleano) con `id` en la pantalla del evento.

### `exit`

`{"v":1,"exit":"session"}` cierra la sesión; `"app"` también cierra el anfitrión. Envíalo al final: el cierre es inmediato y los bloques posteriores se pierden. Un bloque JSON inválido nunca produce una orden de salida.

---

## 8. Buenas prácticas del solicitante

1. Detecta el motor con `ping`/`hello` en lugar de asumir que está presente.
2. Usa `id` estables y actualiza una tarjeta por tema en lugar de crear nuevas.
3. Nunca pongas secretos en un bloque: los bloques pueden verse en registros o buffers del terminal.
4. Mantén los manejadores cortos, deterministas y sin efectos secundarios por defecto.
5. Trata los scripts como código no fiable: solicita solo los permisos que necesites realmente.
6. Mantén iconos de unos pocos kilobytes; cuando se use el encuadre de un flujo de terminal, un bloque completo debe permanecer por debajo de 1 MiB.

---

## 9. Ejemplos y validación

- [`examples/dashboard.json`](examples/dashboard.json) — rejilla responsive + manejadores JS/Python (JSON estricto), proporcionado solo a modo ilustrativo.
- [`examples/dashboard.json5`](examples/dashboard.json5) — el mismo documento con comentarios y sintaxis JSON5 opcional.
- [`examples/form.json`](examples/form.json) — valores de formulario, manejador `change` y clic en el servidor.
- [`schema/tuxedo-ui-v1.schema.json`](schema/tuxedo-ui-v1.schema.json) — esquema de validación.

Cada implementación DEBE ofrecer un arnés de conformidad para cada nivel de conformidad que declare.

## 10. Licencia

TuxedoUI protocol v1 se publica bajo licencia MIT. El logo es Copyright © Denis LALANNE.
