# TuxedoUI protocol — version 1

> JSON based protocol for a responsive UI

> Not to be confused with the bioinformatics tool named Tuxedo.

![TuxedoUI protocol logo](assets/SmartTux.svg)

**English** · [Français](README.fr.md) · [Español](README.es.md)

> A small, transport-agnostic protocol in which a requester sends **responsive screen** descriptions to an engine and receives messages back over a return channel.

**Programming language agnostic.** The protocol defines the document format and the engine contract; it does not mandate a scripting language. An implementation MAY support one or more language hosts, for example JavaScript, Python, Groovy, BeanShell or Bash.

This repository specifies **TuxedoUI protocol version 1** (`"spec": "tuxedo-ui/1"`, `"v": 1`). The base data format is **JSON**; implementations MAY additionally accept **JSON5** or **HJSON** when this is explicitly enabled or negotiated. A conforming engine parses the document, validates it, computes a responsive layout, binds state, renders the screen and dispatches events.

1. a **Tuxedo engine** contract: parse → validate → layout → bind → render → dispatch;
2. a declarative **responsive layout** model (breakpoints, grids, spans, ordering, conditional visibility);
3. embedded **handlers** (`on`) and reusable **scripts** executed by language hosts provided by particular implementations.

## Documents

| Language | Overview | Specification |
|---|---|---|
| English | [README.md](README.md) | [PROTOCOL.md](PROTOCOL.md) |
| Français | [README.fr.md](README.fr.md) | [PROTOCOL.fr.md](PROTOCOL.fr.md) |
| Español | [README.es.md](README.es.md) | [PROTOCOL.es.md](PROTOCOL.es.md) |

## Repository contents

- [`PROTOCOL.md`](PROTOCOL.md) — normative English specification (version 1).
- [`examples/`](examples/) — illustrative documents in strict JSON and optional JSON5; implementations MAY also support HJSON.
- [`schema/tuxedo-ui-v1.schema.json`](schema/tuxedo-ui-v1.schema.json) — JSON Schema (2020-12) for validation.
- [`assets/SmartTux.svg`](assets/SmartTux.svg) — vector logo; PNG source: [`SmartTux.png`](assets/SmartTux.png).
- [`assets/README.md`](assets/README.md) — logo and licensing note.

## Hello, TuxedoUI protocol

> The examples in this repository are provided for illustration only. They do not prescribe a programming language and do not require every implementation to support the same language hosts.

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
| **A** | Static | Document framing, strict JSON, core widgets, `ping`/`hello`, `click` values, `exit`. |
| **B** | Responsive | Layout containers, breakpoints, spans, ordering, state interpolation, `update` mode. |
| **C** | Scripted | `on`, `scripts`, context API, at least one language host. |
| **D** | File mode | `.tuxedo.json` / `.tuxedo.json5` documents, `mount`/`unmount`, diagnostics. |

Levels B–D are additive: conforming engines ignore unknown fields.

## Licence

TuxedoUI protocol is released under the MIT licence. The logo (`assets/SmartTux.png` and `assets/SmartTux.svg`) is Copyright © Denis LALANNE. See [`assets/README.md`](assets/README.md) for details.
