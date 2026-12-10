# Code secret en couleurs

Jeu solo inspiré du Mastermind, créé avec Codex pour l’atelier de technologie émergente. Version du jeu : **0.2.2**. API commune : **0.2**. Version remise J2 : tag [final](https://github.com/Guzel686/code-secret/tree/final). La version J1 reste accessible par le tag [jalon-1](https://github.com/Guzel686/code-secret/tree/jalon-1).

- [Jouer dans le navigateur](https://guzel686.github.io/code-secret/)
- [Consulter le code](https://github.com/Guzel686/code-secret)
- [Lire le rapport d’interface du 9 décembre, avec ses captures](docs/rapport-interface-2026-12-09.html) : télécharger le fichier HTML pour l’ouvrir dans un navigateur.

## Jouer et comprendre les règles

Le programme choisit quatre couleurs parmi rouge, bleu, vert, jaune, orange et violet. Les répétitions sont autorisées. La personne qui joue dispose de dix essais pour trouver les couleurs dans le bon ordre.

Choisir une couleur pour chaque position, puis valider. Pour modifier une couleur, sélectionner d’abord sa position. Une proposition incomplète affiche une explication et ne consomme aucun essai. Après une proposition acceptée, les cases se vident pour préparer le coup suivant ; l’historique conserve la proposition et ses indices.

Une couleur **bien placée** correspond à la bonne couleur à la bonne position. Une couleur **mal placée** est présente ailleurs dans le secret. Chaque occurrence compte une seule fois. Quatre bien placées donnent la victoire, même au dixième essai. Sinon, le dixième essai termine la partie par une défaite. « Nouvelle partie » remet la partie à zéro. Le bouton « Règles » ouvre les explications complètes.

Sources : énoncé du projet édition 2.1, annexe **code-couleurs-1.0**, contrat API commune **0.2**, supports des ateliers 4 à 8 et document d’évaluation fournis en cours. Les bonus et la PWA ne sont pas réalisés.

## Choix faits avec Codex

Une page en HTML, CSS et JavaScript, sans framework, facilite la reprise du projet. L’auteur a demandé des pastilles plutôt que les listes déroulantes initiales et un affichage compact sur téléphone. Les lettres R, B, V, J, O et Vi ainsi que les noms complets permettent d’identifier les couleurs sans se fier uniquement à leur teinte.

Les commandes sont des boutons natifs utilisables à la souris, au toucher et au clavier : Tab pour se déplacer, Entrée ou Espace pour activer, Échap pour fermer les règles. Les libellés « Bien placées » et « Mal placées » remplacent les abréviations jugées peu claires. L’historique défile dans sa propre zone pour conserver tous les essais.

Codex a proposé et écrit une grande partie du code et des tests. L’auteur a fixé le périmètre, demandé les changements d’interface, signalé un défaut et confirmé des essais personnels. Les étapes importantes sont conservées dans les commits.

## Fichiers et reprise

- `index.html` et `style.css` : structure et présentation de la page.
- `game.js` : règles, état de la partie et API commune.
- `app.js` : commandes visibles et affichage de cette même partie.
- `tests/game.test.cjs` et `tests/browser.test.cjs` : tests du moteur et parcours dans le navigateur.
- [Historique des étapes et preuves antérieures](docs/historique-j1-j2.md) : archive du README avant synthèse J2, avec les états d’avancement de l’époque.

Pour jouer localement, ouvrir `index.html` dans un navigateur. Pour les tests moteur, utiliser Node.js et lancer `npm test`. Le parcours navigateur demande aussi Playwright et Chrome/Chromium :

```sh
node --test tests/game.test.cjs tests/browser.test.cjs
```

`CODE_SECRET_BROWSER` indique un navigateur installé ; `CODE_SECRET_URL` permet de tester le site publié plutôt que le fichier local. Dans l’environnement Codex utilisé, `NODE_PATH` pointe vers les modules fournis par son runtime. Les testeurs indépendants des ateliers 7 et 8 sont conservés séparément dans les projets locaux `testeur-api` et `testeur-interface`.

## API commune et vérifications

Ouvrir le jeu avec `?test=1` expose `window.codeSecretTest` : `version`, `getConfig`, `startGame`, `submitGuess` et `getState`. L’API et les commandes visibles utilisent la même partie. Sans ce paramètre, une partie aléatoire démarre directement et l’API de test reste masquée.

Exemple reproductible dans la console du mode test :

```js
const api = window.codeSecretTest;
await api.startGame({secret: ["rouge", "rouge", "bleu", "vert"]});
await api.submitGuess(["rouge", "rouge", "rouge", "rouge"]);
api.getState(); // 1 essai, 2 bien placées et 0 mal placée
```

Les attendus ont été définis avant exécution. Les résultats ci-dessous portent sur les situations testées, sans garantie d’absence de défaut.

| Vérification | Attendu et résultat observé |
| --- | --- |
| Tests du dépôt, relancés le 9 décembre 2026 | **9 tests réussis, 0 échec** : moteur local et interface du site publié. Répétitions, erreurs sans consommation, fins de partie, copies des données, clavier et deux saisies successives. |
| Testeur API indépendant, 2 décembre | **134 cas conformes par jeu**, sur ce jeu et celui du camarade. Configuration, neuf exemples du contrat, autres indices, erreurs, cycle de vie et indépendance des données. Aucun écart ni cas interrompu. |
| Recherche supplémentaire, 2 décembre | **10 387 cas conformes par jeu**. Les 1 296 secrets sont confrontés à huit propositions chacun, plus 19 scénarios de cycle de vie. Certains couples sont répétés. Tous les couples possibles ne sont pas couverts. |
| Interface publiée, 9 décembre | **15 parcours réussis, 0 écart, 0 non vérifié**. Choix et modification des pastilles, saisies de 0 à 3 couleurs refusées, indices, historique, victoire et défaite au dixième, redémarrage, règles, souris, clavier et toucher simulé. Le lien normal et la cohérence entre écran et API sont également contrôlés. |

Exemple UI-03 du rapport : secret rouge–rouge–bleu–vert, proposition de quatre rouges. Attendu : 2 bien placées, 0 mal placée, un essai. Obtenu : résultat identique à l’écran. Les lettres, noms et couleurs des propositions sont aussi comparés à leur ordre attendu.

## Une correction réelle

Avant la correction, après validation, les cases conservaient les couleurs et la quatrième position restait active. Saisir une nouvelle proposition remplaçait seulement cette dernière case. L’auteur a signalé ce défaut.

Un test de deux propositions successives a d’abord échoué sur le commit `118652e` : après la première validation, il attendait les cases vides `["1", "2", "3", "4"]` et obtenait `["R", "B", "V", "J"]`.

Le commit [afcb5c9](https://github.com/Guzel686/code-secret/commit/afcb5c9) vide les choix après un essai accepté si la partie continue, puis remet la position active et le focus sur la première case. L’historique reste intact. Le même test réussit après correction. Les propositions incomplètes conservent leurs choix pour être complétées. Le moteur n’a pas été modifié pour cette correction.

## Essais personnels et retour d’un camarade

**Smartphone réel : Fairphone 3, Chrome.** Après le premier essai mobile, l’auteur a confirmé le 2 décembre sur la version 0.2.2 que les quatre cases se vident, que la saisie repart à la première position et que l’essai précédent reste dans l’historique. Les trois résultats correspondent aux attendus. Ces confirmations se distinguent des simulations automatiques.

**Jeu d’un camarade.** Le 2 décembre, l’auteur a essayé [ce jeu publié](https://maissa004.github.io/code-secret/) et indiqué qu’il fonctionnait bien, sans problème signalé. Les étapes précises, l’appareil et le navigateur ne sont pas renseignés. Les deux personnes ont aussi discuté des 134 tests API réussis et compris que ce résultat ne donne pas une certitude à 100 %.

## Limites et remise J2

Les tests automatisés utilisent Chrome. Le toucher et les formats 375 × 667 et 320 × 568 du rapport d’interface sont simulés. Le lecteur d’écran, le zoom important, tous les navigateurs et toutes les tailles d’écran n’ont pas été vérifiés. L’historique et les règles peuvent défiler. Les tests ne couvrent ni toutes les suites d’actions ni tous les couples secret/proposition et ne valident pas statistiquement le hasard.

La version J2 est repérée par le tag `final`. Le tag `jalon-1` reste conservé. Le document Word transmet les liens du dépôt, du jeu publié et le tag de la version remise. La capsule personnelle de 4 à 5 minutes est à déposer séparément sur Cyberlearn ; les documents personnels et la vidéo restent hors du dépôt public.
