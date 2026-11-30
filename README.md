# TuxedoUI protocol — version 1

> JSON based protocol for a responsive UI

> Not to be confused with the bioinformatics tool named Tuxedo.

![TuxedoUI protocol logo](assets/SmartTux.svg)

**English** · [Français](README.fr.md) · [Español](README.es.md)

> A small, transport-agnostic protocol that lets a server describe **responsive screens** as JSON/JSON5 and attach **event-driven scripts** written in the language of your choice.

This repository specifies **TuxedoUI protocol version 1** (`"spec": "tuxedo-ui/1"`, `"v": 1`). It is a presentation protocol derived from the [TuxedoSSH for Android](https://github.com/2nil-web/TuxedoSSH-for-Android) protocol version 1. It keeps the original OSC framing, widget vocabulary, `ping`/`hello` handshake and JSON-line replies, and adds three things:

1. a **Tuxedo engine** contract: parse → validate → layout → bind → render → dispatch;
2. a declarative **responsive layout** model (breakpoints, grids, spans, ordering, conditional visibility);
3. embedded **handlers** (`on`) and reusable **scripts** executed by pluggable language hosts (JavaScript, Groovy, BeanShell, Python, Bash, …).

The reference language for handlers is **JavaScript**. Other languages are optional capabilities advertised by the engine in its `hello` reply.

## Documents

| Language | Overview | Specification |
|---|---|---|
| English | [README.md](README.md) | [PROTOCOL.md](PROTOCOL.md) |
| Français | [README.fr.md](README.fr.md) | [PROTOCOL.fr.md](PROTOCOL.fr.md) |
| Español | [README.es.md](README.es.md) | [PROTOCOL.es.md](PROTOCOL.es.md) |

## Repository contents

- [`PROTOCOL.md`](PROTOCOL.md) — normative English specification (version 1).
- [`examples/`](examples/) — runnable documents in strict JSON and JSON5.
- [`schema/tuxedo-ui-v1.schema.json`](schema/tuxedo-ui-v1.schema.json) — JSON Schema (2020-12) for validation.
- [`assets/SmartTux.svg`](assets/SmartTux.svg) — vector logo; PNG source: [`SmartTux.png`](assets/SmartTux.png).
- [`assets/README.md`](assets/README.md) — logo and licensing note.

## Hello, TuxedoUI protocol

```json
{
  "v": 1,
  "spec": "tuxedo-ui/1",
  "id": "hello",
  "title": "Hello",
  "layout": { "type": "grid", "columns": { "xs": 1, "md": 2 }, "gap": "md" },
  "state": { "count": 0 },
  "widgets": [
    { "type": "text", "id": "counter", "text": "Click count: {{state.count}}", "style": "subtitle", "span": { "md": 2 } },
    { "type": "button", "id": "inc", "label": "Increment", "style": "primary" },
    { "type": "button", "id": "reset", "label": "Reset", "style": "outline" }
  ],
  "on": {
    "click": [
      {
        "match": "#inc",
        "lang": "js",
        "code": "ctx.state.count++; ctx.setWidget('counter', { text: 'Click count: ' + ctx.state.count });"
      },
      {
        "match": "#reset",
        "lang": "python",
        "code": "ctx.state['count'] = 0\nctx.setWidget('counter', {'text': 'Click count: 0'})"
      }
    ]
  }
}
```

The same document written with JSON5 conveniences is available in [`examples/dashboard.json5`](examples/dashboard.json5).

## Conformance levels

| Level | Name | What an engine MUST implement |
|---|---|---|
| **A** | Static | OSC framing, strict JSON, core widgets, `ping`/`hello`, `click` values, `exit`. |
| **B** | Responsive | Layout containers, breakpoints, spans, ordering, state interpolation, `update` mode. |
| **C** | Scripted | `on`, `scripts`, context API, at least one language host (JavaScript recommended). |
| **D** | File mode | `.tuxedo.json` / `.tuxedo.json5` documents, `mount`/`unmount`, diagnostics. |

Level A is wire-compatible with TuxedoSSH for Android v2.x. Levels B–D are additive: unknown fields are ignored by older clients.

## Licence

TuxedoUI protocol is derived from the protocol written for [TuxedoSSH for Android](https://github.com/2nil-web/TuxedoSSH-for-Android) and is released under the MIT licence. The logo (`assets/SmartTux.png` and `assets/SmartTux.svg`) is Copyright © Denis LALANNE. See [`assets/README.md`](assets/README.md) for details.
