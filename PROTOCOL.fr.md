# TuxedoUI protocol — version 1

> JSON based protocol for a responsive UI

**Statut :** spécification normative · **Version :** TuxedoUI protocol version 1.

Les mots-clés **DOIT**, **NE DOIT PAS**, **DEVRAIT** et **PEUT** sont à interpréter conformément à la RFC 2119.

[English](PROTOCOL.md) · **Français** · [Español](PROTOCOL.es.md)

---

## 0. Portée et vocabulaire

TuxedoUI protocol décrit comment un **requêteur** (un client, un processus côté serveur ou une application) envoie un *document* à un **moteur Tuxedo**, comment ce moteur transforme le document en écran responsive, et comment les messages résultants sont renvoyés au requêteur.

| Terme | Signification |
|---|---|
| **Requêteur** | La partie qui envoie les documents et reçoit les messages du moteur. Il PEUT s’agir d’un client, d’un processus côté serveur ou de toute application. |
| **Moteur Tuxedo** | L’exécutable qui analyse, valide, met en page, affiche et distribue les événements. |
| **Document / écran** | Un objet JSON décrivant un écran. Une session peut contenir plusieurs écrans. |
| **Élément (widget)** | Un composant visuel (`text`, `button`, `input`, `grid`, …). Les conteneurs ont des enfants. |
| **Gestionnaire (handler)** | Un texte interprété par un hôte de langage lors d’un événement. |
| **Événement** | Une occurrence utilisateur ou du cycle de vie (`click`, `change`, `mount`, `resize`, …). |
| **Viewport** | La zone disponible, exprimée en pixels indépendants de la densité (dp) ou en pixels CSS. |
| **Point de rupture (breakpoint)** | Une plage nommée du viewport : `xs`, `sm`, `md`, `lg`, `xl`. |

Le protocole est indépendant du transport. Les documents et les réponses PEUVENT circuler via des sessions SSH, des fichiers, des tubes, des flux HTTP/WebSocket, des canaux en mémoire ou tout autre canal fiable qui préserve le cadrage choisi. Le protocole n’impose pas de transport particulier.

---

## 1. Transport et encadrement

Les transports et les encadrements décrits dans cette section sont fournis à titre indicatif et ne sont pas exhaustifs. Un implémenteur PEUT spécifier un autre transport ou un autre encadrement, à condition d’en documenter le fonctionnement et de préserver les formats de document et de réponse qu’il déclare.

### 1.1 Cadrage d’un flux de terminal (optionnel)

Lorsque le canal aller est un flux d’octets de terminal, un requêteur PEUT encoder un document dans un bloc OSC. OSC (Operating System Command) est une séquence de contrôle de terminal générale ; le code `7770` est un identifiant propre à cette application choisi pour cette liaison optionnelle, et non un format propre à un produit. Les autres transports PEUVENT transporter directement l’objet document, et les implémentations PEUVENT définir d’autres liaisons à condition de conserver les formats de document et de réponse qu’elles déclarent.

Le moteur retire ces blocs du flux ; tout le reste demeure du texte de terminal ordinaire (couleurs ANSI comprises).

```text
ESC ] 7770 ; <payload> BEL          ESC = 0x1B, BEL = 0x07
ESC ] 7770 ; <payload> ESC \        le terminateur « ST » est aussi accepté
```

- `<payload>` DOIT être un objet UTF-8 encodé en JSON strict, ou en JSON5/HJSON lorsque cela est explicitement activé ou négocié pour ce canal. Il NE DOIT PAS contenir de `BEL` ni d’`ESC` bruts : en JSON ces caractères s’écrivent `\u0007` et `\u001b`. Les retours à la ligne internes DOIVENT être écrits `\n`.
- Un bloc de plus de **1 MiB** est ignoré et signalé par un diagnostic.
- Le flux peut être coupé n’importe où entre deux lectures : le moteur DOIT recoler les morceaux.
- Un terminal ordinaire ignore la séquence OSC : un requêteur qui émet des blocs reste utilisable dans un shell classique.
- Une donnée de document invalide n’est jamais perdue en silence : le moteur affiche un diagnostic avec la cause et le début du texte fautif.

### 1.2 Mode fichier

Un document PEUT être enregistré dans un fichier `.tuxedo.json`, `.tuxedo.json5` ou `.tuxedo.hjson`. Le fichier contient directement l’objet document, sans enveloppe OSC. Au chargement, le moteur se comporte comme si un bloc `replace` était arrivé et distribue un événement `mount`.

### 1.3 Formats de données

- **Le JSON strict est le format de données de base et la valeur par défaut, aussi bien pour les documents que pour les réponses.** Le JSON5 et le HJSON PEUVENT être acceptés en entrée lorsqu’ils sont explicitement activés pour le canal, le fichier ou l’implémentation.
- Le JSON5 autorise les commentaires, les virgules finales, les clés non citées, les guillemets simples, les nombres hexadécimaux / signés / commençant par un point, `Infinity`, `NaN` et les échappements étendus. Les échappements ES6 `\u{...}` ne sont pas acceptés. Le HJSON autorise les commentaires, les clés non citées, les virgules optionnelles et des guillemets assouplis. Une implémentation DOIT documenter le dialecte activé.
- Dans le cadrage d’un flux de terminal, les commentaires et les chaînes NE DOIVENT PAS contenir de `BEL` ni d’`ESC` bruts : ces octets terminent le bloc avant analyse.
- Une implémentation PEUT choisir un autre format de réponse, par exemple JSON5, HJSON ou un format propre à l’implémentation. Elle DOIT alors l’annoncer explicitement dans sa réponse `hello` au moyen du champ `replyFormat`, et en garantir la prise en charge effective pour le langage, le transport et l’encadrement qu’elle met en œuvre. Le format annoncé s’applique à tous les messages de réponse de cette implémentation ; en l’absence de déclaration, le JSON strict s’applique.

---

## 2. Le document

```json
{
  "v": 1,
  "spec": "tuxedo-ui/1",
  "id": "tableau",
  "title": "Tableau de bord",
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

### 2.1 Champs de premier niveau

| Champ | Défaut | Rôle |
|---|---|---|
| `v` | `1` | Version du protocole (informatif en v1). |
| `spec` | `"tuxedo-ui/1"` | Identifiant explicite de la spécification, optionnel. |
| `id` | `"main"` | Identifiant de l’écran. Réutiliser un `id` met à jour cet écran. |
| `title` | — | Titre de la carte. **Omis : le titre actuel est conservé.** `null` : le retire. |
| `icon` | — | Icône de la carte (URI de données PNG/SVG ou SVG brut). Omis : conservée ; `null` : retirée. |
| `mode` | `"replace"` | `replace`, `append`, `clear`, `update` (voir §2.2). |
| `reset` | `false` | `true` : oublie les valeurs déjà saisies dans cet écran. |
| `layout` | flux implicite | Description responsive de la mise en page (§3). |
| `theme` | défaut plateforme | Jetons de style : `accent`, `radius`, `spacing`, `density`. |
| `state` | `{}` | État initial de session ; fusionné, non remplacé, lors des mises à jour. |
| `widgets` | — | Liste ordonnée d’éléments (§4). Un bloc sans `widgets` ne crée aucun écran. |
| `on` | `{}` | Gestionnaires d’événements attachés à l’écran (§5). |
| `scripts` | `{}` | Sources de scripts réutilisables, indexées par langue (§5.4). |
| `ping` | `false` | `true` : le moteur répond par `hello` (§7). |
| `exit` | — | `"session"`/`true` ferme la session ; `"app"` ferme aussi l’hôte. |
| `meta` | — | Métadonnées propres à l’application, ignorées par le moteur. |

### 2.2 Sémantique des mises à jour

- Les écrans apparaissent dans l’ordre de première apparition. Créer un nouvel écran fait défiler vers lui ; mettre à jour un écran existant ne déplace pas la vue. Un bloc sans `widgets` ne crée aucun écran ; pour modifier un titre sans contenu, envoyez `{"id":"x","title":null,"mode":"append","widgets":[]}`.
- Les valeurs saisies sont conservées entre mises à jour du même écran tant que les `id` d’éléments restent stables. `mode: "clear"` ou `reset: true` les efface.
- `mode: "replace"` remplace la liste d’éléments. `append` ajoute à la fin. `clear` supprime l’écran. `update` corrige les éléments existants **par `id`** sans changer leur ordre ; les `id` inconnus sont ajoutés à la fin.
- Un élément utilisé directement comme racine du document est accepté comme écran à un seul élément. Dans ce cas le `id` du document est l’identifiant de l’écran : un élément qui a besoin de son propre `id` DOIT donc être placé dans `widgets`.
- Les éléments inconnus sont affichés en gris « (élément inconnu : …) » et les champs inconnus sont ignorés. Cela permet des ajouts compatibles vers l’avant.

### 2.3 Icônes

Le champ `icon` d’un écran ou d’un bouton prend l’une de ces formes :

| Forme | Exemple |
|---|---|
| PNG en base64 | `data:image/png;base64,iVBORw0KGgo…` |
| SVG en base64 | `data:image/svg+xml;base64,PHN2ZyB4bWxucz0i…` |
| SVG brut | `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">…</svg>` |

Les icônes sont dessinées dans un carré (20 dp sur un bouton, 32 dp sur un titre ou une fenêtre de confirmation), en conservant les proportions. Un SVG a besoin d’un `viewBox` ou de `width`/`height`. Taille maximale : 200 000 caractères ; un PNG de plus de 4 mégapixels est refusé. Une icône invalide est ignorée sans erreur. Les scripts SVG et les ressources externes NE DOIVENT PAS être exécutés ni chargés.

---

## 3. Mise en page responsive

La mise en page est déclarative : le serveur décrit l’intention, le moteur choisit la disposition concrète selon le viewport courant.

### 3.1 Points de rupture

| Nom | Largeur minimale | Cible typique |
|---|---|---|
| `xs` | 0 dp | téléphone, portrait |
| `sm` | 480 dp | téléphone, paysage / petite tablette |
| `md` | 768 dp | tablette |
| `lg` | 1024 dp | petit écran d’ordinateur |
| `xl` | 1280 dp | ordinateur / TV |

Toute valeur numérique ou indexée par point de rupture dans `layout` PEUT être fournie sous forme de table, par exemple `"columns": { "xs": 1, "md": 2, "lg": 3 }`.

### 3.2 Objet `layout`

| Champ | Type | Signification |
|---|---|---|
| `type` | `flow`, `stack`, `row`, `grid`, `tabs` | Disposition racine. Défaut `flow`. |
| `columns` | nombre ou table par point de rupture | Nombre de colonnes de la grille. Défaut `1`. |
| `gap` | `xs`, `sm`, `md`, `lg` ou nombre | Espace entre enfants. Défaut `sm`. |
| `align` | `start`, `center`, `end`, `stretch` | Alignement sur l’axe secondaire. |
| `density` | `compact`, `normal`, `comfortable` | Échelle de padding/typographie. |
| `scroll` | `none`, `vertical`, `horizontal`, `auto` | Comportement du débordement. |

### 3.3 Champs de mise en page communs aux éléments

| Champ | Signification |
|---|---|
| `span` | Nombre de colonnes occupées, ou table par point de rupture (`{ "md": 2 }`). |
| `order` | Indice de réordonnancement, ou table par point de rupture. Les valeurs faibles viennent d’abord. |
| `show` | Point de rupture minimal à partir duquel l’élément est visible (`"md"` = md et au-dessus). |
| `hide` | Point de rupture maximal jusqu’auquel l’élément est visible. |
| `visible` | Booléen. Si `false`, l'élément est masqué quelle que soit la taille d'écran. Défaut `true`. |
| `grow` | `true` permet à l’élément d’absorber l’espace restant dans une ligne. |
| `class` | Jetons de style séparés par des espaces ; les jetons inconnus sont ignorés. |

### 3.4 Conteneurs

Les conteneurs sont des éléments avec un tableau `children`. Ils peuvent être imbriqués.

| Type | Comportement |
|---|---|
| `row` | Place les enfants horizontalement ; passe à la ligne suivante si nécessaire. |
| `column` | Place les enfants verticalement. |
| `grid` | Place les enfants dans `columns` pistes ; respecte `span`. |
| `tabs` | Affiche un seul enfant à la fois ; `label` sur chaque enfant nomme l’onglet. |

Exemple :

```json
{
  "type": "grid",
  "columns": { "xs": 1, "md": 2 },
  "children": [
    { "type": "text", "text": "Gauche", "span": { "md": 1 } },
    { "type": "button", "id": "go", "label": "Go", "span": { "md": 1 } }
  ]
}
```

Lorsqu’un conteneur n’est pas pris en charge par un ancien client, ses enfants DEVRAIENT aussi être repris dans une liste `widgets` plate pour la compatibilité de niveau A.

---

## 4. Éléments

Chaque élément est un objet avec un champ `type`. Les champs communs `id`, `span`, `order`, `show`, `hide`, `visible`, `grow`, `class` et `on` sont acceptés sur tous les éléments.

### `text`

```json
{ "type": "text", "id": "status", "text": "Prêt", "style": "normal" }
```

`style` ∈ `normal`, `title`, `subtitle`, `muted`, `error`, `success`, `warning`, `code`. Le texte PEUT contenir des substituts `{{state.cle}}` et `{{values.cle}}` ; le moteur les remplace à l’affichage.

### `divider`

```json
{ "type": "divider" }
```

### `table`

```json
{ "type": "table", "columns": ["Disque", "Taille"], "rows": [["sda", "1T"], ["sdb", 500]], "dense": false }
```

Les cellules sont converties en texte (`null` → vide). Sur un viewport étroit, le tableau défile horizontalement plutôt que de réorganiser ses colonnes.

### `kv`

```json
{ "type": "kv", "items": { "Noyau": "6.18", "Charge": "0.4" } }
{ "type": "kv", "items": [["Noyau", "6.18"], { "k": "Charge", "v": "0.4" }] }
```

### `button`

```json
{ "type": "button", "id": "reboot", "label": "Redémarrer", "style": "danger", "confirm": "Vraiment ?" }
{ "type": "button", "label": "Disques", "send": "lsblk", "newline": true }
```

| Champ | Défaut | Rôle |
|---|---|---|
| `label` | `id` | Texte du bouton. |
| `id` | `label` | Identifiant renvoyé avec `click`. |
| `style` | `primary` | `primary`, `secondary`, `outline`, `danger`. |
| `send` | — | Si présent, envoie ce texte exact à la session et n’émet **aucun** `click`. |
| `newline` | `true` | Avec `send` : ajoute un retour à la ligne final. |
| `confirm` | — | `true` ou un message ; demande confirmation avant l’action. |
| `icon` | — | Icône avant le libellé et dans la fenêtre de confirmation. |

Les boutons consécutifs sont regroupés sur une même ligne et passent à la ligne suivante si nécessaire.

### `input`

```json
{ "type": "input", "id": "name", "label": "Nom", "default": "x", "placeholder": "…", "kind": "text" }
```

`kind` ∈ `text`, `password`, `number`, `email`, `search`. `secret: true` est un synonyme accepté de `password` ; `numeric: true` de `number`. La valeur est incluse dans `values` à chaque événement.

### `select`

```json
{ "type": "select", "id": "mode", "label": "Mode", "options": ["rapide", { "label": "Complet", "value": "full" }], "default": "rapide" }
```

Une option est une chaîne ou `{label, value}`. Sans `default`, la première option est sélectionnée.

### `checkbox`

```json
{ "type": "checkbox", "id": "dry", "label": "Simulation", "default": true }
```

### `progress`

```json
{ "type": "progress", "label": "Copie", "value": 0.4, "text": "40 %" }
{ "type": "progress", "label": "Attente" }
```

`value` de 0 à 1, ou `percent` de 0 à 100. Sans valeur, la barre est indéterminée. Pour l’animer, réémettez l’écran avec un correctif `update`.

### `image`

```json
{ "type": "image", "src": "data:image/png;base64,…", "alt": "État", "width": 48 }
```

Par défaut, seules les URI de données sont chargées. Les URL externes nécessitent l’autorisation `net.media`.

---

## 5. Événements et scripts

### 5.1 Catalogue d’événements

| Événement | Déclencheur | `event.value` |
|---|---|---|
| `mount` | Création de l’écran ou de l’élément | `null` |
| `unmount` | Suppression de l’écran ou de l’élément | `null` |
| `click` | Bouton sans `send` | identifiant du bouton |
| `change` | Valeur validée de `input`, `select`, `checkbox` | nouvelle valeur |
| `input` | Chaque frappe dans un `input` | chaîne courante |
| `focus` / `blur` | Le champ gagne / perd le focus | `null` |
| `submit` | Entrée pressée dans un conteneur de formulaire | valeurs courantes |
| `resize` | Le viewport franchit un point de rupture | nom du point de rupture |
| `error` | Échec d’analyse, de mise en page ou de gestionnaire | objet de diagnostic |
| `<custom>` | Émis par `ctx.emit` | défini par le gestionnaire |

### 5.2 Déclarer des gestionnaires

Un objet `on` associe un nom d’événement à un gestionnaire ou à un tableau de gestionnaires. Un gestionnaire est :

| Champ | Signification |
|---|---|
| `match` | Sélecteur d’`id` (`"#id"`) ou `"*"` pour n’importe quelle cible. Défaut `"*"`. |
| `lang` | Identifiant de langue : `js`, `groovy`, `beanshell`, `python`, `bash`. Défaut `js`. |
| `code` | Source en ligne. |
| `call` | Nom d’une fonction déclarée dans `scripts[lang]`. Mutuellement exclusif avec `code`. |
| `timeout` | Budget en millisecondes ; valeur par défaut selon la langue (§5.5). |
| `permissions` | Capacités supplémentaires demandées par ce gestionnaire. |

`on` peut apparaître sur un élément (il gère les événements de cet élément) ou sur le document (il reçoit les événements qui remontent). Les gestionnaires s’exécutent dans l’ordre de déclaration ; ceux de l’élément passent avant ceux du document.

```json
{
  "on": {
    "click": [
      { "match": "#inc", "lang": "js", "code": "ctx.state.n = (ctx.state.n || 0) + 1; ctx.update('counter', { text: 'n = ' + ctx.state.n });" },
      { "match": "#log", "lang": "python", "call": "log_click" }
    ],
    "mount": { "lang": "js", "code": "ctx.log('info', 'écran prêt')" }
  },
  "scripts": {
    "python": "def log_click(ctx):\n    ctx.emit('audit', {'widget': ctx.event.widget})\n"
  }
}
```

### 5.3 API de contexte

Ces noms sont disponibles dans tous les hôtes de langage (avec la casse idiomatique : `ctx.state` en JS/Groovy, `ctx['state']` en Python, `CTX_STATE` en Bash).

| Nom | Description |
|---|---|
| `event.type` | Nom de l’événement. |
| `event.screen` / `event.widget` | Identifiants de l’écran / de l’élément. |
| `event.value` | Donnée utile de l’événement. |
| `event.values` | Table de toutes les valeurs identifiées de l’écran. |
| `event.breakpoint` | Point de rupture courant (`xs`…`xl`). |
| `event.time` | Horodatage ISO-8601. |
| `ctx.state` | Objet d’état de session modifiable. |
| `ctx.values` | Raccourci vers `event.values`. |
| `ctx.language` | Identifiant de langue du gestionnaire courant. |
| `ctx.setWidget(id, patch)` | Corrige un élément par son `id`. |
| `ctx.update(screenId, patch)` | Corrige un écran (mêmes champs qu’un bloc document). |
| `ctx.render(screenId)` | Réaffiche un écran à partir de son document mémorisé. |
| `ctx.emit(name, data)` | Envoie un événement personnalisé au serveur. |
| `ctx.send(text, newline)` | Écrit du texte sur l’entrée standard. Nécessite `transport.send`. |
| `ctx.log(level, message)` | Écrit un diagnostic de débogage. |
| `ctx.preventDefault()` | Annule l’action par défaut de l’élément, y compris `send`. |
| `ctx.stopPropagation()` | Empêche la remontée vers les gestionnaires du document. |

Valeurs de retour d’un gestionnaire :

- `false` — équivalent à `preventDefault()`.
- objet JSON — fusionné comme correctif dans l’écran courant.
- chaîne — envoyée comme une ligne JSON strict après enveloppage dans `{"event":"script","data":…}`.
- toute autre valeur — ignorée.

### 5.4 Registre des langages

Le protocole est programming language agnostic. Le registre ci-dessous est indicatif : une implémentation PEUT prendre en charge n’importe quel sous-ensemble de ce registre, ou d’autres langages, à condition de les annoncer dans `hello`.

| Identifiant | Statut | Hôte suggéré |
|---|---|---|
| `js` | optionnel | Sous-ensemble ECMAScript 2020 (QuickJS / GraalJS / Rhino) |
| `groovy` | optionnel | Groovy 4 avec un `Binding` restreint |
| `beanshell` | optionnel | BeanShell 2.x |
| `python` | optionnel | Python 3.11+ avec builtins restreints |
| `bash` | optionnel, sur opt-in | Bash 5 avec environnement nettoyé |

Règles :

- Un moteur DOIT annoncer les identifiants pris en charge dans sa réponse `hello` (`languages`).
- Un gestionnaire dans une langue non prise en charge DOIT être ignoré et signalé par un diagnostic ; il NE DOIT PAS casser l’affichage.
- Les moteurs DEVRAIENT figer l’API de l’hôte : aucun accès implicite au système de fichiers, au réseau, aux processus ou à la réflexion sauf autorisation explicite.
- Un document PEUT déclarer des autorisations par défaut : `"permissions": ["transport.send"]`.

### 5.5 Bac à sable et cycle de vie

- Budget d’exécution par défaut : 100 ms (`js`, `groovy`, `beanshell`, `python`), 500 ms (`bash`). Un moteur PEUT plafonner à 1000 ms.
- En cas de dépassement, le moteur annule le gestionnaire, émet un événement `error` et poursuit l’affichage.
- Les scripts s’exécutent après la mise en page et avant la frame suivante. Les gestionnaires DOIVENT être Tolérants à l’idempotence : ne pas supposer une exécution unique pour les événements `input`.
- Les gestionnaires `bash` NE DOIVENT PAS recevoir le source du document dans une ligne de commande shell ; utilisez des vecteurs d’arguments sans environnement lorsque c’est possible.

---

## 6. Contrat du moteur

Un moteur conforme traite chaque bloc dans cet ordre :

1. **Encadrer** — extraire le document de la liaison de transport choisie (bloc OSC de terminal, fichier, message de flux, …) ; appliquer la limite de 1 MiB lorsque la liaison en définit une.
2. **Analyser** — JSON strict, ou JSON5/HJSON si activé.
3. **Valider** — contrôler la forme de l’objet ; ignorer les champs inconnus ; conserver les diagnostics.
4. **Normaliser** — résoudre les points de rupture, les défauts et les alias (`secret` → `kind: password`).
5. **Fusionner** — appliquer `mode`, `reset` et la fusion de l’état.
6. **Mettre en page** — calculer pistes, `span`, ordre et visibilité pour le viewport courant.
7. **Lier** — connecter les éléments à l’état et aux valeurs.
8. **Afficher** — produire l’arbre de vue natif de la plateforme.
9. **Distribuer** — exécuter les gestionnaires de `mount` puis les événements suivants.
10. **Rapporter** — envoyer les messages de résultat au requêteur dans le format de réponse annoncé dans `hello` (JSON strict par défaut).

Les niveaux de conformité sont définis dans [`README.fr.md`](README.fr.md). Les niveaux sont cumulatifs : un moteur qui déclare le niveau C DOIT aussi satisfaire A et B.

---

## 7. Messages du moteur vers le requêteur

Chaque message est **un objet terminé par `\n`** sur le canal de retour. Le JSON strict est le format par défaut ; lorsqu’un autre format est annoncé dans `hello` via le champ `replyFormat`, tous les messages de réponse DOIVENT utiliser ce format déclaré. Lorsque le canal aller est une session de terminal, le moteur écrit la réponse sur l’entrée standard, où elle est lue comme une ligne tapée au clavier.

### `hello`

```json
{"event":"hello","app":"example-requester","protocol":1,"spec":"tuxedo-ui/1","engine":"example-engine/1.0","replyFormat":"json","languages":["js","python"],"viewport":{"width":360,"height":740,"breakpoint":"xs"}}
```

Les valeurs de l’exemple sont fournies à titre indicatif. Ce message permet de détecter le moteur, de négocier les langages de scripts et de déclarer le format des réponses. Émettez `{"v":1,"ping":true}` puis attendez `hello` quelques secondes ; sans réponse, retombez sur une interface texte.

### `click`, `change`, `custom`

```json
{"event":"click","screen":"form","button":"submit","values":{"name":"sauvegarde","mode":"fast","dry":true},"viewport":{"breakpoint":"md"},"t":"2026-11-30T12:00:00Z"}
```

```json
{"event":"custom","screen":"form","widget":"*","name":"audit","data":{"widget":"save"},"values":{}}
```

`button` est conservé comme alias de l’élément ciblé pour les événements `click` ; les autres événements ciblés utilisent `widget`. Un moteur PEUT inclure les deux champs lorsque la cible possède un `id`. `values` contient la valeur courante de chaque `input` (chaîne), `select` (valeur de l’option) et `checkbox` (booléen) ayant un `id` sur l’écran de l’événement.

### `exit`

`{"v":1,"exit":"session"}` ferme la session ; `"app"` ferme aussi l’hôte. Envoyez-le en dernier : la fermeture est immédiate et les blocs suivants sont perdus. Un bloc JSON invalide ne produit jamais d’ordre de sortie.

---

## 8. Bonnes pratiques côté requêteur

1. Détectez le moteur avec `ping`/`hello` plutôt que de supposer sa présence.
2. Utilisez des `id` stables et mettez à jour une carte par sujet plutôt que d’en créer de nouvelles.
3. Ne mettez jamais de secret dans un bloc : les blocs peuvent être visibles dans les journaux ou les mémoires tampons du terminal.
4. Gardez les gestionnaires courts, déterministes et sans effet de bord par défaut.
5. Traitez les scripts comme du code non fiable : ne demandez que les autorisations réellement nécessaires.
6. Gardez des icônes de quelques kilo-octets ; lorsque le cadrage d’un flux de terminal est utilisé, un bloc entier doit rester sous 1 MiB.

---

## 9. Exemples et validation

- [`examples/dashboard.json`](examples/dashboard.json) — grille responsive + gestionnaires JS/Python (JSON strict), fourni à titre indicatif.
- [`examples/dashboard.json5`](examples/dashboard.json5) — le même document avec commentaires et syntaxe JSON5 optionnelle.
- [`examples/form.json`](examples/form.json) — valeurs de formulaire, gestionnaire `change` et clic côté serveur.
- [`schema/tuxedo-ui-v1.schema.json`](schema/tuxedo-ui-v1.schema.json) — schéma de validation.

Chaque implémentation DOIT fournir un harnais de conformité pour chacun des niveaux de conformité qu’elle revendique.

## 10. Licence

TuxedoUI protocol v1 est publié sous licence MIT. Le logo est Copyright © Denis LALANNE.
