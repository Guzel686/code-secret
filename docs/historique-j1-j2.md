# Code secret en couleurs

Jeu solo inspiré du Mastermind, réalisé avec Codex dans le cadre de l’atelier de technologie émergente. L’objectif est une application simple, compréhensible et utilisable sur ordinateur et smartphone.

Version actuelle : **0.2.2**, correction de la saisie du 2 décembre 2026. La version J1 (0.1.0) est conservée par le tag `jalon-1`. Pour jouer, ouvrir `index.html` dans un navigateur. Choisir quatre couleurs et valider. Au clavier : Tab pour changer de commande, Entrée ou Espace pour activer une pastille ; Échap ferme les règles.

Jeu publié : https://guzel686.github.io/code-secret/
Dépôt : https://github.com/Guzel686/code-secret
Version remise J1 : tag [`jalon-1`](https://github.com/Guzel686/code-secret/tree/jalon-1). Ce tag repère la version remise ; le site peut évoluer après ce jalon.

Les fichiers `index.html` et `style.css` décrivent la page et son apparence. `game.js` contient les règles ; `app.js` relie les commandes visibles au même moteur que l’API. Aucune installation ni connexion n’est nécessaire pour jouer localement.

## Atelier 7 du 2 décembre 2026 : testeur indépendant

Un projet local séparé, `testeur-api`, a été créé pour tester les jeux publiés via leur API, sans importer leur moteur et sans ajouter le bonus de mutation. Sources : contrat API 0.2, annexe code-couleurs-1.0 et support de l’atelier 7.

| Jeu publié | Prévus | Lancés | Conformes | Écarts | Sans résultat | Non lancés |
| --- | --- | --- | --- | --- | --- | --- |
| https://guzel686.github.io/code-secret/ | 134 | 134 | 134 | 0 | 0 | 0 |
| https://maissa004.github.io/code-secret/ | 134 | 134 | 134 | 0 | 0 | 0 |

Les deux rapports finaux HTML et JSON se trouvent dans le dossier local `testeur-api/rapports`, séparé du dépôt du jeu : `guzel686-github-io-code-secret-2026-12-02T10-12-46-623Z` et `maissa004-github-io-code-secret-2026-12-02T10-12-50-687Z`. Chaque HTML contient sa capture ; il peut être partagé seul. Ils portent la même empreinte SHA-256 de suite `de6427e7bae91e34c0f3c5eeee2b7101bad22e627dc6946bbda6b43f6dfc4b1a` et le même lanceur. La version affichée de notre jeu testé est 0.2.2 ; celle de l’autre jeu est 0.4.

**Attendus.** Configuration exacte et état initial du contrat ; neuf exemples T01–T09 ; 72 autres couples de codes reproductibles. L’oracle de comptage est indépendant du jeu : somme des minimums des effectifs par couleur, moins les couleurs bien placées. Les autres cas vérifient erreurs et priorités, refus sans consommation, fins de partie, redémarrage et copies des données. La suite couvre 6 cas accès/configuration, 20 démarrages, 81 indices, 17 refus, 4 cycles de vie et 6 indépendances de données. Les attentes ont été écrites avant les appels ; les détails attendu/obtenu figurent dans les rapports.

**Observé.** Les quatre fonctions ont été exercées sur les deux jeux, avec 134 cas conformes par URL. Aucun essai interrompu ni non lancé. Codex a aussi examiné les captures : proposition de quatre rouges dans l’historique, 2 bien placées, 0 mal placée et compteur à 1/10 dans les deux interfaces après l’appel API au secret connu.

**Outils et limites.** Node.js lance le programme et génère les rapports ; Playwright pilote Chrome avec un contexte neuf par URL ; la suite JavaScript compare les réponses aux attendus ; HTML et JSON exposent les résultats. Aucune série n’est annoncée exhaustive. Ces résultats ne prouvent pas toutes les combinaisons, tous les navigateurs ni la qualité du hasard ; l’inspection visuelle ne couvre qu’un cas. Le testeur conserve les cas non lancés et les interruptions s’il en rencontre. Une nouvelle modification du testeur impose de relancer les deux jeux avec la même suite.

Discussion avec le binôme confirmée par l’auteur le 2 décembre 2026 : les deux personnes ont compris que 134 cas ont été exécutés par jeu sans problème détecté dans ces cas, mais que cela ne garantit pas une absence de défaut à 100 %, puisque toutes les combinaisons et situations possibles n’ont pas été testées. Aucun changement du jeu, aucun nouveau tag de rendu et aucun bonus n’ont été réalisés pour cet atelier.

**Essai manuel du jeu du binôme.** Le 2 décembre 2026, après avoir essayé https://maissa004.github.io/code-secret/, l’auteur indique que le jeu fonctionne bien et ne signale aucun problème. Les étapes précises, l’appareil et le navigateur ne sont pas renseignés. Ce retour complète les tests API automatisés sans prouver tous les comportements possibles.

### Recherche supplémentaire de défauts demandée par le professeur

À la demande de l’auteur, `extra.cjs` dans le testeur séparé élargit les vérifications, sans introduire de défaut volontaire et sans modifier les jeux. Même suite exécutée sur les deux sites le 2 décembre 2026 : **10 387 cas supplémentaires prévus, lancés et conformes par jeu ; 0 écart, 0 sans résultat, 0 non lancé**.

La série G comprend 10 368 essais de comptage : chacun des 1 296 secrets possibles est confronté aux six propositions uniformes, à son inverse et à lui-même. Chaque proposition part d’une partie neuve. Certains couples sont répétés pour les secrets uniformes ou symétriques. L’oracle indépendant recherche l’appariement maximal des occurrences restantes après les bien placées ; il est autocontrôlé par la formule des effectifs.

Les 19 cas de la série H vérifient les victoires à chacun des coups 1 à 10, des démarrages invalides après la fin, des refus successifs à différents compteurs, la défaite après un refus à neuf et le rechargement du mode test.

Rapports locaux dans `testeur-api/rapports` : `guzel686-github-io-supplement-2026-12-02T10-36-26-022Z.html` et `maissa004-github-io-supplement-2026-12-02T10-36-53-381Z.html`, avec leurs JSON. Même script SHA-256 `e25cfb1c7c3f9065b6fa60f021fc16123c33a57473ba9811a70052d26fca857b` sur les deux jeux.

**Interprétation : aucun nouvel écart détecté.** Tous les secrets ont été exercés, mais pas les 1 679 616 couples secret/proposition ni toutes les suites d’actions. Cela renforce la confiance sans garantir l’absence de défaut. Les nouveaux rapports restent à transmettre et discuter ; l’échange déjà confirmé concernait les 134 cas initiaux.

## Correction du deuxième essai du 2 décembre 2026

**Défaut signalé par l’auteur.** En version 0.2.1 (`118652e`), les cases restaient remplies après validation. La quatrième position restait active : sélectionner quatre nouvelles couleurs remplaçait successivement cette seule case, au lieu de préparer une nouvelle proposition. Les tests existants ne couvraient pas deux saisies complètes successives dans l’interface.

**Scénario et attendu, fixés avant correction.** Imposer le secret violet–violet–violet–violet. Jouer rouge–bleu–vert–jaune. Attendu : un essai conservé dans l’historique, quatre cases vides numérotées 1 à 4, position 1 active et focus sur celle-ci. Saisir ensuite orange–violet–orange–violet : l’historique doit contenir exactement les deux propositions, compteur à 2. Une saisie de trois couleurs ensuite doit être refusée en conservant ces trois choix et les deux essais précédents.

**Avant.** Le nouveau test automatisé « Deux essais successifs » échoue sur `118652e` : attendu `["1", "2", "3", "4"]`, obtenu `["R", "B", "V", "J"]`. Le diagnostic du 25 novembre sur le site publié avait aussi montré qu’une deuxième saisie orange–violet–orange–violet affichait rouge–bleu–vert–violet.

**Correction.** Lorsqu’une proposition est acceptée et que la partie continue, l’interface vide les quatre choix et remet la position active et le focus sur la première case. L’historique métier reste intact. Un refus conserve la saisie ; victoire et défaite conservent leurs commandes désactivées. Le moteur `game.js` ne change pas.

**Après.** Même test, non modifié après correction : réussi. Commande locale `node --test tests/game.test.cjs tests/browser.test.cjs` : **9 tests exécutés, 9 réussis, 0 échec** le 2 décembre. Le nouveau test couvre deux propositions successives, leurs historiques exacts, le compteur, le focus, puis une saisie incomplète conservée et complétée. Le test d’interface existant continue de couvrir API, clavier, règles, victoire au dixième essai, redémarrage et formats mobiles simulés. Réessai manuel confirmé par l’auteur le 2 décembre 2026 sur son téléphone (Fairphone 3 avec Chrome, appareil et navigateur indiqués lors du premier essai mobile), version publiée 0.2.2 (`afcb5c9`) : les quatre cases se vident, la saisie repart à la première position et l’essai précédent reste dans l’historique. Résultat attendu et observé concordants pour ces trois contrôles.

## Évolution J2 du 25 novembre 2026

### Coupe de victoire

À la demande de l’auteur, la version 0.2.1 ajoute une coupe 🏆 au message de victoire. Aucun effet animé ni changement des règles ; le test navigateur vérifie sa présence lors de la victoire au dixième essai.

### Clarification des indices

Retour de l’auteur sur la version à pastilles : le reste de la présentation convient, mais « Bien / Mal » et « 0 / 1 » sont peu compréhensibles. Modification ciblée du 25 novembre : chaque essai affiche désormais « Bien placées : 0 » puis « Mal placées : 1 » sur deux lignes. Attendu : libellés explicites sans modifier les indices calculés, les commandes ni le format compact. Obtenu localement : 8 tests réussis, avec vérification des textes et absence de débordement de page aux quatre formats du test navigateur. Moteur et tag J1 inchangés.

**Avant modification.** L’auteur confirme le bon fonctionnement de la version à listes déroulantes sur son vrai smartphone **Fairphone 3, Chrome** : sélection et validation de quatre couleurs, un essai consommé, indices et historique lisibles, aucun problème signalé. Il demande ensuite des pastilles identifiables et une interface plus compacte.

**Choix validé avec l’auteur.** Quatre emplacements numérotés et six pastilles R, B, V, J, O et Vi. Le nom complet reste affiché sous chaque couleur et est accessible aux lecteurs d’écran. Toucher une pastille remplit la position active et passe à la suivante ; toucher un emplacement permet de le modifier avant validation. Les boutons natifs fonctionnent aussi au clavier. Le bouton « Règles » ouvre une fenêtre avec les règles complètes ; le rappel 4 couleurs / 10 essais / répétitions reste affiché. Aucune règle ni fonction API ne change. Pas de PWA, de sauvegarde de partie ou de bouton QR ajouté.

**Attendu avant vérification.** Refuser trois couleurs sans essai ; accepter et compter quatre couleurs ; permettre une modification avant validation ; conserver les indices API et l’état à l’écran ; ouvrir et fermer les règles au clavier ; garder les commandes et les dix essais accessibles sur mobile sans défilement global aux formats ciblés.

**Obtenu le 25 novembre.** `node --test tests/game.test.cjs tests/browser.test.cjs` : **8 tests réussis, 0 échec** sur la version locale 0.2.0. Le parcours navigateur a été adapté aux boutons. Il vérifie les cas précédents, la victoire au dixième essai et le redémarrage. Pas de débordement horizontal ou vertical de la page après dix essais à **375 × 667, 360 × 640, 320 × 568 et 1280 × 800** pixels, avec zoom standard. L’historique dispose d’une région défilante accessible au clavier : les dix essais restent dans le document, sans être supprimés. Capture mobile 375 × 667 examinée visuellement.

**Limites.** Le premier retour Fairphone concernait la version à listes ; le réessai de la version 0.2.2 à pastilles est maintenant confirmé dans la section de correction du 2 décembre. Des écrans plus petits, le zoom ou des polices agrandies peuvent nécessiter un défilement pour préserver la lisibilité. Les règles défilent dans leur fenêtre si nécessaire. Les vérifications de l’API ont depuis été élargies dans la section Atelier 7 ; elles restent limitées aux cas décrits.

**Exercice 6.1, essai manuel API avant modification.** L’auteur a ouvert le jeu publié avec `?test=1`, constaté `version: "0.2"` et les quatre fonctions, puis imposé rouge–rouge–bleu–vert. Départ observé : `playing`, 0 essai, historique vide. Une proposition de quatre rouges envoyée via `submitGuess` a donné 2 bien placées, 0 mal placée, 1 essai, `lastError: null` ; l’écran et la console correspondent selon sa confirmation. Ce test ciblé ne prouve pas tous les points du contrat.

Les sections de cadrage et de vérification J1 ci-dessous décrivent la version initiale à listes et ses preuves historiques.

## Règles et sources

Références : énoncé du projet édition 2.1, annexe `code-couleurs-1.0`, contrat API commune 0.2, atelier 5 du 18 novembre 2026 et atelier 4 du 11 novembre 2026 (exercices 4.1 et 4.2). Documents fournis dans la conversation ; supports de cours conservés dans le dossier voisin `jeu`.

- Code secret aléatoire de quatre couleurs parmi rouge, bleu, vert, jaune, orange, violet. Répétitions autorisées.
- Dix essais maximum ; une proposition complète contient quatre couleurs ordonnées.
- Une proposition invalide est expliquée et ne consomme aucun essai.
- Compter les couleurs bien placées, puis les mal placées parmi les occurrences restantes. Chaque occurrence compte une seule fois.
- Quatre bien placées donnent la victoire, même au dixième essai. Sinon, dix essais donnent la défaite.
- L’historique reste visible. Après la fin, seul un redémarrage permet de rejouer.
- L’API 0.2 utilise la même partie que l’interface ; aucun secret n’est exposé dans son état.

## Choix

Proposition de conception de Codex : une seule page, quatre listes de couleurs avec leurs noms et un aperçu coloré, deux boutons et un historique. Les noms permettent de jouer sans devoir distinguer les nuances. HTML, CSS et JavaScript sans framework pour faciliter la compréhension et la reprise.

Périmètre : base des ateliers 4 et 5. Les exercices bonus ne sont pas réalisés.

Question ouverte : l’affichage et les commandes seront-ils assez pratiques sur mon smartphone ? À vérifier sur un appareil réel, en notant son modèle et le résultat.

## Vérifications

### Essais manuels de l’auteur

Résultats déclarés par l’auteur le **18 novembre 2026**, sur **Chrome**, à partir du jeu publié (code du commit `c41e6fd`).

| Test | Attendu | Résultat déclaré |
| --- | --- | --- |
| 1 — Trois couleurs | Refus expliqué ; compteur à 0/10 et historique vide | Réussi |
| 2 — Ajout de la quatrième couleur | Compteur à 1/10 ; proposition et indices dans l’historique ; erreur effacée | Réussi |
| 3 — Nouvelle partie | Compteur à 0/10, historique et indices vidés, quatre choix réinitialisés et erreur effacée | Réussi |
| 4 — Répétitions | Secret imposé rouge–rouge–bleu–vert ; quatre rouges donnent 2 bien placées et 0 mal placée, compteur à 1/10 | Réussi |
| 5 — Victoire | Dans la même partie, rouge–rouge–bleu–vert donne 4 bien placées et 0 mal placée, victoire en 2 essais, validation désactivée | Réussi |

Les cinq résultats ont été confirmés par l’auteur après exécution manuelle sur Chrome. Pour les tests 4 et 5, le secret a été imposé avec `window.codeSecretTest.startGame` en mode `?test=1`, sans redémarrage entre les deux propositions.

### Retour du binôme

Retour transmis par l’auteur le **19 novembre 2026**, sur le jeu publié.

| Manipulation | Attendu | Observé selon le retour transmis |
| --- | --- | --- |
| Valider trois couleurs | Refus sans consommer d’essai | Conforme |
| Valider quatre couleurs | Un essai ajouté avec ses indices | Conforme |
| Nouvelle partie | Remise à zéro | Conforme |
| Jouer librement | Partie utilisable ; signaler les problèmes | Aucun problème signalé ; une partie gagnée en 6 essais |

Navigateur, appareil et date exacte d’exécution non précisés. Une partie gagnée ne valide pas tous les indices possibles.

### Atelier 5 et préparation J1

Scénarios définis le 18 novembre 2026 avant réexécution, version de départ `6c32992` :

| Type | Départ connu et action | Résultat attendu | Obtenu |
| --- | --- | --- | --- |
| Normal | Secret rouge–bleu–vert–jaune ; proposer rouge–vert–bleu–orange | 1 bien placée, 2 mal placées ; 1 essai et 1 entrée | Conforme, test moteur automatisé T01 |
| Limite | Secret rouge–rouge–bleu–vert ; proposer rouge–rouge–rouge–rouge | 2 bien placées, 0 mal placée ; 1 essai et 1 entrée | Conforme, moteur et interface automatisés |
| Négatif | Nouvelle partie ; sélectionner trois couleurs et valider | Refus expliqué ; 0 essai et historique vide | Conforme, moteur et interface automatisés |

Exercice 5.2 : réutiliser `tests/game.test.cjs` et `tests/browser.test.cjs`, sans modifier les règles. Le premier compare les nombres calculés aux valeurs attendues ; le second actionne la vraie page et vérifie les textes, le compteur et l’historique. Aucun bonus de mutation volontaire n’est réalisé.

Exécution du 18 novembre : `node --test tests/game.test.cjs tests/browser.test.cjs` ; **8 tests exécutés, 8 réussis, 0 échec** sur le code du commit `6c32992` (seul le README a changé depuis). Chrome sans fenêtre, fichiers locaux, largeur mobile simulée. Playwright est fourni par l’environnement Codex via `NODE_PATH` ; `CODE_SECRET_BROWSER` indique le chemin du navigateur installé. À cette étape locale, aucun essai personnel de l’auteur n’est revendiqué. La vérification ultérieure du site publié est décrite ci-dessous.

Publication vérifiée le 18 novembre 2026 : les mêmes commandes ont donné **8 réussites et 0 échec**, cette fois avec `CODE_SECRET_URL=https://guzel686.github.io/code-secret/`. Les sept tests du moteur restent locaux ; le scénario navigateur ouvre la vraie URL publique et joue plusieurs coups, vérifie une saisie refusée, l’historique, l’API, une victoire au dixième essai, le redémarrage et le clavier. Jeu publié correspondant au commit `c41e6fd` ; les fichiers du jeu n’ont pas changé pour la préparation du tag. La seule adaptation du test est le choix de l’URL par la variable `CODE_SECRET_URL`.

Contrôle final du 19 novembre 2026 : même commande, **8 tests réussis, 0 échec**, dont le scénario navigateur sur le site publié. Les cinq fichiers du jeu (`index.html`, `style.css`, `game.js`, `app.js`, `package.json`) sont inchangés depuis la version testée par l’auteur et son binôme.

Préparation J1 (20 novembre au soir) :

- [x] Jeu local, README et AGENTS dans le même projet ; étapes enregistrées en commits.
- [x] Trois scénarios, résultats attendus puis obtenus ; tests automatisés réutilisés et exécutés.
- [x] Choix de conception et ajout de la première version expliqués ci-dessous.
- [x] Relire les documents et réaliser les cinq essais personnels (confirmations de l’auteur).
- [x] Publier le dépôt et GitHub Pages, puis ouvrir le lien publié et jouer un coup (contrôle automatisé).
- [x] Recueillir le retour du binôme sur ce jeu : conforme, partie gagnée en 6 essais.
- [x] Documents relus par l’auteur ; version de remise repérée par le tag `jalon-1` sur GitHub.
- [ ] Remplacer `nomdefamille` dans le nom du Word final puis le déposer sur Cyberlearn ; le fichier reste hors du dépôt public.

Pas de vidéo demandée à J1. La copie privée des conversations pour l’étude reste facultative et à effectuer personnellement selon les consentements ; elle ne va pas dans le dépôt public.

Résultats attendus définis avant la réalisation :

| Cas | Manipulation | Attendu | Observé |
| --- | --- | --- | --- |
| Proposition incomplète | Nouvelle partie, sélectionner trois couleurs, valider | Refus expliqué, zéro essai consommé, historique vide | Conforme, moteur et interface testés automatiquement |
| Proposition valide avec répétitions | Secret de test rouge–rouge–bleu–vert, proposer quatre rouges | Deux bien placées, zéro mal placée, un essai et une entrée d’historique | Conforme, moteur et interface testés automatiquement |

Vérifications exécutées le 11 novembre 2026 sur la version locale 0.1.0 :

- `node --test tests/game.test.cjs` (ou `npm test`) : **7 tests réussis**. Ils couvrent aussi les neuf exemples du contrat, les priorités d’erreur, un démarrage invalide sans mutation, la victoire au dixième essai, la défaite, le refus après la fin, le redémarrage et l’indépendance des données retournées.
- `node --test tests/browser.test.cjs` : **1 scénario navigateur réussi**, dans Chrome sans fenêtre avec Playwright. Il contrôle les deux cas du tableau, une action de l’interface relue par l’API, une victoire commandée par l’API visible à l’écran, le redémarrage et une sélection au clavier. Il vérifie aussi l’absence de l’API sans `?test=1`, l’état initial `not-started` avec ce paramètre et l’absence de débordement horizontal à 390 × 844 pixels. Ce test nécessite Playwright et Chromium ; la variable `CODE_SECRET_BROWSER` permet de choisir le chemin d’un navigateur Chrome installé.

Correction du test navigateur : le premier contrôle utilisait `isDisabled()` sur le groupe `fieldset` et obtenait `false`, bien que les commandes enfants soient désactivées. Le contrôle porte maintenant sur le vrai bouton « Valider la proposition » : attendu `true`, obtenu `true`. Il s’agit d’une correction de la vérification, pas d’un défaut de comptage du jeu.

Le cadrage de l’exercice 4.1 est enregistré dans le commit `a179812`. La première version jouable est enregistrée dans le commit suivant, intitulé « Créer et vérifier la première version — exercice 4.2 ».

Ajout expliqué pour J1 : le cadrage seul ne permettait pas de jouer. Ajout d’une page avec quatre sélecteurs et d’un moteur commun au jeu et à l’API. Avant validation, les choix restent modifiables. Avec seulement trois couleurs, le moteur refuse la saisie et l’interface affiche l’explication sans ajouter d’essai. Les deux premiers scénarios du tableau vérifient cet ajout. Codex a proposé et réalisé la structure ; l’auteur a confirmé les cinq essais manuels et a relu les documents ; le retour du binôme est consigné ci-dessus.

## API commune

Ouvrir `index.html?test=1` expose `window.codeSecretTest`. Sans ce paramètre, l’API n’est pas exposée et une partie aléatoire démarre directement. En mode test, cliquer sur « Nouvelle partie » ou utiliser `startGame()` pour démarrer.

Exemple dans la console du navigateur :

```js
const api = window.codeSecretTest;
await api.startGame({ secret: ["rouge", "rouge", "bleu", "vert"] });
await api.submitGuess(["rouge", "rouge", "rouge", "rouge"]);
api.getState(); // 1 essai, 2 bien placées, 0 mal placée
```

Le secret imposé est réservé aux vérifications prévues par le contrat 0.2. Aucun formulaire supplémentaire ni robot des exercices bonus n’est ajouté.

## Limites

Jeu et API vérifiés sur les cas indiqués, localement et via le scénario navigateur publié ; les tests ne prouvent pas tous les comportements possibles ni la conformité complète de l’API. Reste à faire : les cases ouvertes de J1 ci-dessus, puis pour J2 le contrôle complet de conformité de l’API, un essai sur un vrai smartphone, le retour sur le jeu d’un camarade et la capsule. Pour J1, un ajout expliqué avait été documenté selon l’atelier 5. Pour J2, une correction réelle avec preuve avant/après est maintenant décrite dans la section du 2 décembre.
