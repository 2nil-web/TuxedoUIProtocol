# TuxedoUI protocol — version 1

> JSON based protocol for a responsive UI

**Status:** normative specification · **Version:** TuxedoUI protocol version 1.

The key words **MUST**, **MUST NOT**, **SHOULD**, **MAY** are to be interpreted as described in RFC 2119.

[English](PROTOCOL.md) · [Français](PROTOCOL.fr.md) · [Español](PROTOCOL.es.md)

---

## 0. Scope and vocabulary

TuxedoUI protocol describes how a **requester** (a client, server-side process or application) sends a *document* to a **Tuxedo engine**, how that engine turns the document into a responsive screen, and how the resulting messages are returned to the requester.

| Term | Meaning |
|---|---|
| **Requester** | The party that sends documents and receives engine messages. It MAY be a client, a server-side process or any application. |
| **Tuxedo engine** | The runtime that parses, validates, lays out, renders and dispatches events. |
| **Document / screen** | One JSON object describing a screen. A session may contain several screens. |
| **Widget** | A visual element (`text`, `button`, `input`, `grid`, …). Containers hold children. |
| **Handler** | Text interpreted by a language host when an event occurs. |
| **Event** | A user or lifecycle occurrence (`click`, `change`, `mount`, `resize`, …). |
| **Viewport** | The available area, expressed in device-independent pixels (dp) or CSS pixels. |
| **Breakpoint** | A named viewport range: `xs`, `sm`, `md`, `lg`, `xl`. |

The protocol is transport-agnostic. Documents and replies MAY be carried over SSH sessions, files, pipes, HTTP/WebSocket streams, in-memory channels or any other reliable channel that preserves the chosen framing. The protocol does not mandate a particular transport.

---

## 1. Transport and framing

The transports and framings described in this section are indicative and not exhaustive. An implementer MAY specify another transport or framing, provided its operation is documented and the document and reply formats it declares are preserved.

### 1.1 Terminal-stream framing (optional)

When the forward channel is a terminal byte stream, a requester MAY encode a document in an OSC block. OSC (Operating System Command) is a general terminal control sequence; code `7770` is an application-specific identifier chosen for this optional binding, not a product-specific format. Other transports MAY carry the document object directly, and implementations MAY define other bindings provided that the document and reply formats they declare are preserved.

The engine removes these blocks from the stream; everything else remains ordinary terminal text (ANSI colours included).

```text
ESC ] 7770 ; <payload> BEL          ESC = 0x1B, BEL = 0x07
ESC ] 7770 ; <payload> ESC \        the ST terminator is also accepted
```

- `<payload>` MUST be a UTF-8 object encoded in strict JSON, or in JSON5/HJSON when explicitly enabled or negotiated for that channel. It MUST NOT contain raw `BEL` or `ESC`; in JSON these are written `\u0007` and `\u001b`. Internal line breaks MUST be written `\n`.
- A block larger than **1 MiB** is ignored and reported as a diagnostic.
- A stream may be split anywhere between two reads; the engine MUST reassemble fragments.
- An ordinary terminal ignores the OSC sequence, so a requester that emits blocks stays usable in a classic shell.
- Invalid document data is never silently dropped: the engine shows a diagnostic containing the reason and the beginning of the faulty text.

### 1.2 File mode

A document MAY be stored in a `.tuxedo.json`, `.tuxedo.json5` or `.tuxedo.hjson` file. The file contains the document object directly, with no OSC wrapper. When loaded, the engine behaves as if a `replace` block had arrived and dispatches a `mount` event.

### 1.3 Data formats

- **Strict JSON is the base data format and the default, for both documents and replies.** JSON5 and HJSON MAY be accepted as input when explicitly enabled for the channel, file or implementation.
- JSON5 allows comments, trailing commas, unquoted identifiers, single quotes, hexadecimal / signed / leading-dot numbers, `Infinity`, `NaN` and extended escapes. ES6 `\u{...}` escapes are not accepted. HJSON allows comments, unquoted keys, optional commas and relaxed quoting. An implementation MUST document which dialect is enabled.
- In terminal-stream framing, comments and strings MUST NOT contain raw `BEL` or `ESC`: those bytes terminate the block before parsing.
- An implementation MAY choose a different reply format, for example JSON5, HJSON or an implementation-defined format. It MUST then announce it explicitly in its `hello` reply using the `replyFormat` field, and MUST implement it consistently for the language, transport and framing it uses. The announced format applies to all reply messages from that implementation; if no format is declared, strict JSON applies.

---

## 2. The document

```json
{
  "v": 1,
  "spec": "tuxedo-ui/1",
  "id": "dashboard",
  "title": "Dashboard",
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

### 2.1 Top-level fields

| Field | Default | Role |
|---|---|---|
| `v` | `1` | Protocol version (informational in v1). |
| `spec` | `"tuxedo-ui/1"` | Optional explicit specification identifier. |
| `id` | `"main"` | Screen identifier. Reusing an `id` updates that screen. |
| `title` | — | Card title. **Omitted: keep the current title.** `null`: remove it. |
| `icon` | — | Card icon (PNG/SVG data URI or raw SVG). Omitted: keep; `null`: remove. |
| `mode` | `"replace"` | `replace`, `append`, `clear`, `update` (see §2.3). |
| `reset` | `false` | `true`: forget values previously entered in this screen. |
| `layout` | implicit flow | Responsive layout description (§3). |
| `theme` | platform default | Design tokens: `accent`, `radius`, `spacing`, `density`. |
| `state` | `{}` | Initial session state; merged, not replaced, on updates. |
| `widgets` | — | Ordered list of widgets (§4). A block without `widgets` creates no screen. |
| `on` | `{}` | Event handlers attached to the screen (§5). |
| `scripts` | `{}` | Reusable script sources keyed by language (§5.4). |
| `ping` | `false` | `true`: the engine replies with `hello` (§7). |
| `exit` | — | `"session"`/`true` closes the session; `"app"` also closes the host. |
| `meta` | — | Application-defined metadata, ignored by the engine. |

### 2.2 Update semantics

- Screens appear in order of first appearance. Creating a new screen scrolls to it; updating an existing one does not. A block without `widgets` creates no screen; to change a title without content, send `{"id":"x","title":null,"mode":"append","widgets":[]}`.
- Entered values are preserved across updates of the same screen while widget `id`s remain stable. `mode: "clear"` or `reset: true` clears them.
- `mode: "replace"` replaces the widget list. `append` adds at the end. `clear` removes the screen. `update` patches existing widgets **by id** without changing their order; unknown ids are appended.
- A widget object used directly as the document root is accepted as a one-widget screen. In that case the document's `id` is the screen id, so widgets that need their own `id` SHOULD be placed inside `widgets`.
- Unknown widgets are rendered as “(unknown widget: …)” and unknown fields are ignored. This allows forward-compatible additions.

### 2.3 Icons

The `icon` field of a screen or button is one of:

| Form | Example |
|---|---|
| Base64 PNG | `data:image/png;base64,iVBORw0KGgo…` |
| Base64 SVG | `data:image/svg+xml;base64,PHN2ZyB4bWxucz0i…` |
| Raw SVG | `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">…</svg>` |

Icons are drawn in a square (20 dp on a button, 32 dp on a title or dialog), preserving aspect ratio. An SVG needs a `viewBox` or `width`/`height`. Maximum icon size is 200,000 characters; PNGs above 4 megapixels are rejected. Invalid icons are ignored, not reported as errors. SVG scripts and external resources MUST NOT be executed or loaded.

---

## 3. Responsive layout

Layout is declarative: the server describes intent, the engine chooses the concrete arrangement for the current viewport.

### 3.1 Breakpoints

| Name | Minimum width | Typical target |
|---|---|---|
| `xs` | 0 dp | phone, portrait |
| `sm` | 480 dp | phone, landscape / small tablet |
| `md` | 768 dp | tablet |
| `lg` | 1024 dp | small desktop |
| `xl` | 1280 dp | desktop / TV |

Any numeric or per-breakpoint value in `layout` MAY be given as a map, for example `"columns": { "xs": 1, "md": 2, "lg": 3 }`.

### 3.2 `layout` object

| Field | Type | Meaning |
|---|---|---|
| `type` | `flow`, `stack`, `row`, `grid`, `tabs` | Root arrangement. Default `flow`. |
| `columns` | number or breakpoint map | Number of grid columns. Default `1`. |
| `gap` | `xs`, `sm`, `md`, `lg` or number | Space between children. Default `sm`. |
| `align` | `start`, `center`, `end`, `stretch` | Cross-axis alignment. |
| `density` | `compact`, `normal`, `comfortable` | Padding/typography scale. |
| `scroll` | `none`, `vertical`, `horizontal`, `auto` | Overflow behaviour. |

### 3.3 Common widget layout fields

| Field | Meaning |
|---|---|
| `span` | Number of columns occupied, or a breakpoint map (`{ "md": 2 }`). |
| `order` | Reordering index, or a breakpoint map. Lower values come first. |
| `show` | Minimum breakpoint at which the widget is visible (`"md"` means md and above). |
| `hide` | Maximum breakpoint at which the widget is visible. |
| `visible` | Boolean. If `false`, the widget is hidden regardless of screen size. Default `true`. |
| `grow` | `true` lets the widget absorb remaining space in a row. |
| `class` | Space-separated styling tokens; unknown tokens are ignored. |

### 3.4 Containers

Containers are widgets with a `children` array. They may be nested.

| Type | Behaviour |
|---|---|
| `row` | Places children horizontally; wraps to a new line when needed. |
| `column` | Places children vertically. |
| `grid` | Places children in `columns` tracks; honours `span`. |
| `tabs` | Shows one child at a time; `label` on each child names the tab. |

Example:

```json
{
  "type": "grid",
  "columns": { "xs": 1, "md": 2 },
  "children": [
    { "type": "text", "text": "Left", "span": { "md": 1 } },
    { "type": "button", "id": "go", "label": "Go", "span": { "md": 1 } }
  ]
}
```

When a container is not supported by an older client, its children SHOULD also be mirrored in a flat `widgets` list for Level A compatibility.

---

## 4. Widgets

Every widget is an object with a `type`. Common fields `id`, `span`, `order`, `show`, `hide`, `visible`, `grow`, `class` and `on` are accepted on all widgets.

### `text`

```json
{ "type": "text", "id": "status", "text": "Ready", "style": "normal" }
```

`style` ∈ `normal`, `title`, `subtitle`, `muted`, `error`, `success`, `warning`, `code`. Text MAY contain `{{state.key}}` and `{{values.key}}` placeholders; the engine substitutes them at render time.

### `divider`

```json
{ "type": "divider" }
```

### `table`

```json
{ "type": "table", "columns": ["Disk", "Size"], "rows": [["sda", "1T"], ["sdb", 500]], "dense": false }
```

Cells are converted to text (`null` → empty). On narrow viewports the table scrolls horizontally rather than reflowing columns.

### `kv`

```json
{ "type": "kv", "items": { "Kernel": "6.18", "Load": "0.4" } }
{ "type": "kv", "items": [["Kernel", "6.18"], { "k": "Load", "v": "0.4" }] }
```

### `button`

```json
{ "type": "button", "id": "reboot", "label": "Reboot", "style": "danger", "confirm": "Really?" }
{ "type": "button", "label": "Disks", "send": "lsblk", "newline": true }
```

| Field | Default | Role |
|---|---|---|
| `label` | `id` | Button text. |
| `id` | `label` | Identifier returned with `click`. |
| `style` | `primary` | `primary`, `secondary`, `outline`, `danger`. |
| `send` | — | If present, send this exact text to the session and emit **no** `click`. |
| `newline` | `true` | With `send`: append a final newline. |
| `confirm` | — | `true` or a message; ask before acting. |
| `icon` | — | Icon before the label and in the confirmation dialog. |

Consecutive buttons are grouped on the same line and wrap as needed.

### `input`

```json
{ "type": "input", "id": "name", "label": "Name", "default": "x", "placeholder": "…", "kind": "text" }
```

`kind` ∈ `text`, `password`, `number`, `email`, `search`. `secret: true` is accepted as a synonym of `password`; `numeric: true` as a synonym of `number`. The value is included in `values` on every event.

### `select`

```json
{ "type": "select", "id": "mode", "label": "Mode", "options": ["fast", { "label": "Full", "value": "full" }], "default": "fast" }
```

An option is a string or `{label, value}`. Without `default`, the first option is selected.

### `checkbox`

```json
{ "type": "checkbox", "id": "dry", "label": "Dry run", "default": true }
```

### `progress`

```json
{ "type": "progress", "label": "Copy", "value": 0.4, "text": "40%" }
{ "type": "progress", "label": "Waiting" }
```

`value` is 0–1, or `percent` is 0–100. Without a value the bar is indeterminate. Animate by re-emitting the screen with an `update` patch.

### `image`

```json
{ "type": "image", "src": "data:image/png;base64,…", "alt": "Status", "width": 48 }
```

Only data URIs are loaded by default. External URLs require the `net.media` permission.

---

## 5. Events and scripting

### 5.1 Event catalogue

| Event | Trigger | `event.value` |
|---|---|---|
| `mount` | Screen or widget created | `null` |
| `unmount` | Screen or widget removed | `null` |
| `click` | Button without `send` | button id |
| `change` | Committed value of `input`, `select`, `checkbox` | new value |
| `input` | Each keystroke in an `input` | current string |
| `focus` / `blur` | Field gains / loses focus | `null` |
| `submit` | Enter pressed in a form-like container | current values |
| `resize` | Viewport crosses a breakpoint | breakpoint name |
| `error` | Parse, layout or handler failure | diagnostic object |
| `<custom>` | Emitted by `ctx.emit` | handler-defined |

### 5.2 Declaring handlers

An `on` object maps an event name to one handler or an array of handlers. A handler is:

| Field | Meaning |
|---|---|
| `match` | Widget id selector (`"#id"`) or `"*"` for any target. Default `"*"`. |
| `lang` | Language id: `js`, `groovy`, `beanshell`, `python`, `bash`. Default `js`. |
| `code` | Inline source text. |
| `call` | Name of a function declared in `scripts[lang]`. Mutually exclusive with `code`. |
| `timeout` | Millisecond budget; defaults per language (§5.5). |
| `permissions` | Extra capabilities requested by this handler. |

`on` may appear on a widget (handles that widget's events) or on the document (receives bubbled events). Handlers run in declaration order; widget handlers run before document handlers.

```json
{
  "on": {
    "click": [
      { "match": "#inc", "lang": "js", "code": "ctx.state.n = (ctx.state.n || 0) + 1; ctx.update('counter', { text: 'n = ' + ctx.state.n });" },
      { "match": "#log", "lang": "python", "call": "log_click" }
    ],
    "mount": { "lang": "js", "code": "ctx.log('info', 'screen ready')" }
  },
  "scripts": {
    "python": "def log_click(ctx):\n    ctx.emit('audit', {'widget': ctx.event.widget})\n"
  }
}
```

### 5.3 Context API

These names are available in every language host (with idiomatic casing: `ctx.state` in JS/Groovy, `ctx['state']` in Python, `CTX_STATE` in Bash).

| Name | Description |
|---|---|
| `event.type` | Event name. |
| `event.screen` / `event.widget` | Screen / widget ids. |
| `event.value` | Event payload. |
| `event.values` | Map of all identified field values on the screen. |
| `event.breakpoint` | Current breakpoint (`xs`…`xl`). |
| `event.time` | ISO-8601 timestamp. |
| `ctx.state` | Mutable session state object. |
| `ctx.values` | Shortcut for `event.values`. |
| `ctx.language` | Current handler language id. |
| `ctx.setWidget(id, patch)` | Patch one widget by id. |
| `ctx.update(screenId, patch)` | Patch a screen (same fields as a document block). |
| `ctx.render(screenId)` | Re-render a screen from its stored document. |
| `ctx.emit(name, data)` | Send a custom event message to the server. |
| `ctx.send(text, newline)` | Write text to the session stdin. Requires `transport.send`. |
| `ctx.log(level, message)` | Write a debug diagnostic. |
| `ctx.preventDefault()` | Cancel the widget's default action (including `send`). |
| `ctx.stopPropagation()` | Prevent bubbling to document handlers. |

Handler return values:

- `false` — equivalent to `preventDefault()`.
- JSON object — merged as a patch into the current screen.
- string — sent as one strict JSON line after wrapping in `{"event":"script","data":…}`.
- anything else — ignored.

### 5.4 Language registry

The protocol is programming language agnostic. The registry below is illustrative: an implementation MAY support any subset of it, or other languages, provided it advertises them in `hello`.

| Id | Status | Suggested host |
|---|---|---|
| `js` | optional | ECMAScript 2020 subset (QuickJS / GraalJS / Rhino) |
| `groovy` | optional | Groovy 4 with a restricted `Binding` |
| `beanshell` | optional | BeanShell 2.x |
| `python` | optional | Python 3.11+ restricted builtins |
| `bash` | optional, opt-in | Bash 5 with a scrubbed environment |

Rules:

- An engine MUST advertise supported ids in its `hello` reply (`languages` array).
- A handler in an unsupported language MUST be ignored and reported as a diagnostic; it MUST NOT break rendering.
- Engines SHOULD freeze the host API: no ambient filesystem, network, process or reflection access unless explicitly granted.
- A document MAY declare default permissions: `"permissions": ["transport.send"]`.

### 5.5 Sandbox and lifecycle

- Default execution time budget: 100 ms (`js`, `groovy`, `beanshell`, `python`), 500 ms (`bash`). An engine MAY cap this at 1000 ms.
- On timeout, the engine cancels the handler, emits an `error` event and continues rendering.
- Scripts run after layout and before the next frame. Handlers MUST be idempotent-friendly: do not assume a single execution for `input` events.
- `bash` handlers MUST NOT receive the document source through a shell command line; use environment-free argument vectors where available.

---

## 6. Engine contract

A conforming engine processes each block in this order:

1. **Frame** — extract the document from the selected transport binding (terminal OSC block, file, stream message, …); enforce the 1 MiB limit where the binding defines one.
2. **Parse** — strict JSON, or JSON5/HJSON when enabled.
3. **Validate** — check object shape; ignore unknown fields; keep diagnostics.
4. **Normalize** — resolve breakpoints, defaults, aliases (`secret` → `kind: password`).
5. **Merge** — apply `mode`, `reset` and state merging.
6. **Layout** — compute tracks, spans, order and visibility for the current viewport.
7. **Bind** — connect widgets to state and values.
8. **Render** — emit the platform-native view tree.
9. **Dispatch** — run handlers for `mount` and later events.
10. **Report** — send result messages to the requester in the reply format declared in `hello` (strict JSON by default).

Conformance levels are defined in [`README.md`](README.md). Levels are cumulative: an engine claiming level C MUST also satisfy A and B.

---

## 7. Messages from the engine to the requester

Each message is **one object terminated by `\n`** on the reply channel. Strict JSON is the default; when another format is announced in `hello` via the `replyFormat` field, all reply messages MUST use that declared format. When the forward channel is a terminal session, the engine writes the reply to standard input, where it is read like a line typed at the keyboard.

### `hello`

```json
{"event":"hello","app":"example-requester","protocol":1,"spec":"tuxedo-ui/1","engine":"example-engine/1.0","replyFormat":"json","languages":["js","python"],"viewport":{"width":360,"height":740,"breakpoint":"xs"}}
```

The example values are illustrative. This message is used to detect the engine, negotiate script languages and declare the reply format. Emit `{"v":1,"ping":true}` and wait a few seconds for `hello`; without a reply, fall back to a text interface.

### `click`, `change`, `custom`

```json
{"event":"click","screen":"form","button":"submit","values":{"name":"backup","mode":"fast","dry":true},"viewport":{"breakpoint":"md"},"t":"2026-11-30T12:00:00Z"}
```

```json
{"event":"custom","screen":"form","widget":"*","name":"audit","data":{"widget":"save"},"values":{}}
```

`button` is retained as an alias for the target widget on `click` events; other targeted events use `widget`. An engine MAY include both fields when the target has an id. `values` contains the current value of every `input` (string), `select` (option value) and `checkbox` (boolean) with an `id` on the event's screen.

### `exit`

`{"v":1,"exit":"session"}` closes the session; `"app"` also closes the host. Send it last: closing is immediate and following blocks are lost. An invalid JSON block never produces an exit command.

---

## 8. Requester-side best practices

1. Detect the engine with `ping`/`hello` instead of assuming it is present.
2. Use stable `id`s and update one card per subject instead of creating new ones.
3. Never put secrets in a block: blocks may be visible in logs or terminal buffers.
4. Keep handlers short, deterministic and side-effect-free by default.
5. Treat scripts as untrusted code: request only the permissions you actually need.
6. Keep icons a few kilobytes; where terminal framing is used, the whole block must stay below 1 MiB.

---

## 9. Examples and validation

- [`examples/dashboard.json`](examples/dashboard.json) — responsive grid + JS/Python handlers (strict JSON), provided for illustration only.
- [`examples/dashboard.json5`](examples/dashboard.json5) — same document with comments and optional JSON5 syntax.
- [`examples/form.json`](examples/form.json) — form values, `change` handlers and server-side click.
- [`schema/tuxedo-ui-v1.schema.json`](schema/tuxedo-ui-v1.schema.json) — validation schema.

Every implementation MUST provide a conformance harness for each conformance level it claims.

## 10. Licence

TuxedoUI protocol v1 is released under the MIT licence. The logo is Copyright © Denis LALANNE.
