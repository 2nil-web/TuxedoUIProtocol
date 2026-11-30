# TuxedoUI protocol — versión 1

> JSON based protocol for a responsive UI

> No confundir con la herramienta de bioinformática llamada Tuxedo.

![Logo de TuxedoUI protocol](assets/SmartTux.svg)

[English](README.md) · [Français](README.fr.md) · **Español**

> Un protocolo pequeño e independiente del transporte que permite a un servidor describir **pantallas responsive** en JSON/JSON5 y asociarles **scripts controlados por eventos** en el lenguaje que se prefiera.

Este repositorio especifica **TuxedoUI protocol versión 1** (`"spec": "tuxedo-ui/1"`, `"v": 1`). Es un protocolo de presentación derivado del protocolo versión 1 de [TuxedoSSH for Android](https://github.com/2nil-web/TuxedoSSH-for-Android). Conserva el encuadre OSC original, el vocabulario de widgets, el saludo `ping`/`hello` y las respuestas en líneas JSON, y añade tres cosas:

1. un **motor Tuxedo**: analizar → validar → maquetar → enlazar → renderizar → despachar eventos;
2. un modelo **responsive** declarativo (puntos de ruptura, rejillas, ocupación de columnas, orden, visibilidad condicional);
3. **manejadores** (`on`) y **scripts** reutilizables ejecutados por alojamientos de lenguaje intercambiables (JavaScript, Groovy, BeanShell, Python, Bash, …).

El lenguaje de referencia para los manejadores es **JavaScript**. Los demás idiomas son capacidades opcionales que el motor anuncia en su respuesta `hello`.

## Documentos

| Idioma | Presentación | Especificación |
|---|---|---|
| English | [README.md](README.md) | [PROTOCOL.md](PROTOCOL.md) |
| Français | [README.fr.md](README.fr.md) | [PROTOCOL.fr.md](PROTOCOL.fr.md) |
| Español | [README.es.md](README.es.md) | [PROTOCOL.es.md](PROTOCOL.es.md) |

## Contenido del repositorio

- [`PROTOCOL.es.md`](PROTOCOL.es.md) — especificación normativa en español (versión 1).
- [`examples/`](examples/) — documentos ejecutables en JSON estricto y JSON5.
- [`schema/tuxedo-ui-v1.schema.json`](schema/tuxedo-ui-v1.schema.json) — esquema JSON (2020-12) de validación.
- [`assets/SmartTux.svg`](assets/SmartTux.svg) — logo vectorial; fuente PNG: [`SmartTux.png`](assets/SmartTux.png).
- [`assets/README.md`](assets/README.md) — nota sobre el logo y su licencia.

## Hola, TuxedoUI protocol

```json
{
  "v": 1,
  "spec": "tuxedo-ui/1",
  "id": "hola",
  "title": "Hola",
  "layout": { "type": "grid", "columns": { "xs": 1, "md": 2 }, "gap": "md" },
  "state": { "count": 0 },
  "widgets": [
    { "type": "text", "id": "counter", "text": "Clics: {{state.count}}", "style": "subtitle", "span": { "md": 2 } },
    { "type": "button", "id": "inc", "label": "Incrementar", "style": "primary" },
    { "type": "button", "id": "reset", "label": "Reiniciar", "style": "outline" }
  ],
  "on": {
    "click": [
      {
        "match": "#inc",
        "lang": "js",
        "code": "ctx.state.count++; ctx.setWidget('counter', { text: 'Clics: ' + ctx.state.count });"
      },
      {
        "match": "#reset",
        "lang": "python",
        "code": "ctx.state['count'] = 0\nctx.setWidget('counter', {'text': 'Clics: 0'})"
      }
    ]
  }
}
```

El mismo documento con las ventajas de JSON5 está en [`examples/dashboard.json5`](examples/dashboard.json5).

## Niveles de conformidad

| Nivel | Nombre | Lo que el motor DEBE implementar |
|---|---|---|
| **A** | Estático | Encuadre OSC, JSON estricto, widgets básicos, `ping`/`hello`, valores de `click`, `exit`. |
| **B** | Responsive | Contenedores de maquetación, puntos de ruptura, `span`, orden, interpolación de estado, modo `update`. |
| **C** | Con scripts | `on`, `scripts`, API de contexto, al menos un alojamiento de lenguaje (se recomienda JavaScript). |
| **D** | Archivo | Documentos `.tuxedo.json` / `.tuxedo.json5`, `mount`/`unmount`, diagnósticos. |

El nivel A es compatible a nivel de cable con TuxedoSSH for Android v2.x. Los niveles B a D son aditivos: los clientes antiguos ignoran los campos desconocidos.

## Licencia

TuxedoUI protocol se deriva del protocolo escrito para [TuxedoSSH for Android](https://github.com/2nil-web/TuxedoSSH-for-Android) y se publica bajo licencia MIT. El logo (`assets/SmartTux.png` y `assets/SmartTux.svg`) es Copyright © Denis LALANNE. Consulta [`assets/README.md`](assets/README.md) para los detalles.
