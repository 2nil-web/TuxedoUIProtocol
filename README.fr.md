# TuxedoUI protocol — version 1

> JSON based protocol for a responsive UI

> À ne pas confondre avec l’outil de bio-informatique nommé Tuxedo.

![Logo de TuxedoUI protocol](assets/SmartTux.svg)

[English](README.md) · **Français** · [Español](README.es.md)

> Un petit protocole, indépendant du transport, dans lequel un client (requêteur) envoie des descriptions d’**écrans responsive** à un moteur et reçoit des messages en retour.

**Programming language agnostic.** Le protocole définit le format du document et le contrat du moteur ; il n’impose aucun langage de script. Une implémentation PEUT prendre en charge un ou plusieurs hôtes de langage, par exemple JavaScript, Python, Groovy, BeanShell ou Bash.

Ce dépôt spécifie **TuxedoUI protocol version 1** (`"spec": "tuxedo-ui/1"`, `"v": 1`). Le format de données de base est le **JSON** ; les implémentations PEUVENT également accepter **JSON5** ou **HJSON** lorsque cela est explicitement activé ou négocié. Un moteur conforme analyse le document, le valide, calcule une mise en page responsive, lie l’état, affiche l’écran et distribue les événements.

1. un **moteur Tuxedo** : analyser → valider → mettre en page → lier → afficher → distribuer les événements ;
2. un modèle **responsive** déclaratif (points de rupture, grilles, occupation de colonnes, ordre, visibilité conditionnelle) ;
3. des **gestionnaires** (`on`) et des **scripts** réutilisables exécutés par des hôtes de langage fournis par les implémentations.

## Documents

| Langue | Présentation | Spécification |
|---|---|---|
| English | [README.md](README.md) | [PROTOCOL.md](PROTOCOL.md) |
| Français | [README.fr.md](README.fr.md) | [PROTOCOL.fr.md](PROTOCOL.fr.md) |
| Español | [README.es.md](README.es.md) | [PROTOCOL.es.md](PROTOCOL.es.md) |

## Contenu du dépôt

- [`PROTOCOL.fr.md`](PROTOCOL.fr.md) — spécification normative en français (version 1).
- [`examples/`](examples/) — documents fournis à titre indicatif en JSON strict et en JSON5 optionnel ; les implémentations PEUVENT aussi prendre en charge HJSON.
- [`schema/tuxedo-ui-v1.schema.json`](schema/tuxedo-ui-v1.schema.json) — schéma JSON (2020-12) de validation.
- [`assets/SmartTux.svg`](assets/SmartTux.svg) — logo vectoriel ; source PNG : [`SmartTux.png`](assets/SmartTux.png).
- [`assets/README.md`](assets/README.md) — note sur le logo et sa licence.

## Bonjour, TuxedoUI protocol

> Les exemples de ce dépôt sont fournis à titre indicatif. Ils n’imposent aucun langage de programmation et n’obligent pas les implémentations à prendre en charge les mêmes hôtes de langage.

```json
{
  "v": 1,
  "spec": "tuxedo-ui/1",
  "id": "bonjour",
  "title": "Bonjour",
  "layout": { "type": "grid", "columns": { "xs": 1, "md": 2 }, "gap": "md" },
  "state": { "count": 0 },
  "widgets": [
    { "type": "text", "id": "counter", "text": "Clics : {{state.count}}", "style": "subtitle", "span": { "md": 2 } },
    { "type": "button", "id": "inc", "label": "Incrémenter", "style": "primary" },
    { "type": "button", "id": "reset", "label": "Réinitialiser", "style": "outline" }
  ],
  "on": {
    "click": [
      {
        "match": "#inc",
        "lang": "js",
        "code": "ctx.state.count++; ctx.setWidget('counter', { text: 'Clics : ' + ctx.state.count });"
      },
      {
        "match": "#reset",
        "lang": "python",
        "code": "ctx.state['count'] = 0\nctx.setWidget('counter', {'text': 'Clics : 0'})"
      }
    ]
  }
}
```

Le même document avec les commodités du JSON5 se trouve dans [`examples/dashboard.json5`](examples/dashboard.json5).

## Niveaux de conformité

| Niveau | Nom | Ce que le moteur DOIT implémenter |
|---|---|---|
| **A** | Statique | Cadrage du document, JSON strict, éléments de base, `ping`/`hello`, valeurs `click`, `exit`. |
| **B** | Responsive | Conteneurs de mise en page, points de rupture, `span`, ordre, interpolation d’état, mode `update`. |
| **C** | Scripté | `on`, `scripts`, API de contexte, au moins un hôte de langage. |
| **D** | Fichier | Documents `.tuxedo.json` / `.tuxedo.json5`, `mount`/`unmount`, diagnostics. |

Les niveaux B à D sont additifs : les moteurs conformes ignorent les champs inconnus.

## Licence

TuxedoUI protocol est publié sous licence MIT. Le logo (`assets/SmartTux.png` et `assets/SmartTux.svg`) est Copyright © Denis LALANNE. Consultez [`assets/README.md`](assets/README.md) pour les détails.
