# Fiche projet : L'école à la maison

*État au 8 décembre 2026, version 3.4.0.*
*À tenir à jour après chaque version.*

## 1. Le projet

C'est une appli web de révisions scolaires, faite par un parent pour ses enfants et partagée avec des familles amies, de la grande section au CM2.

Toutes les explications et tous les textes de l'appli sont en français.

## 2. Architecture technique

### L'appli

- L'appli tient dans **un seul fichier `index.html`**, d'environ 4 800 lignes. Elle est écrite en JavaScript classique, sans framework, et tout le code tient dans une seule fonction englobante.
- Elle est hébergée sur **GitHub Pages**, en **PWA** :
  - `manifest.webmanifest` ;
  - `sw.js`, un service worker qui fonctionne en réseau d'abord. Il ne met en cache que la page de l'appli elle-même ;
  - les icônes.
- Les **données** sont rangées dans le stockage local du navigateur, sous la clé `ecole-maison-v1`. Elles fonctionnent hors ligne.
- Chaque version a deux numéros, à faire évoluer ensemble :
  - `APP_VERSION`, dans `index.html`, affiché en bas de l'écran des profils et des réglages de la famille ;
  - `VERSION`, dans `sw.js`.

### La synchronisation (facultative)

- Le serveur est un **Google Apps Script**, `serveur-synchro-Code.gs`. Il est déployé en application Web : « Exécuter en tant que : Moi », « Accès : Tout le monde ».
- Les données de chaque famille sont stockées dans un fichier JSON du Drive. Le nom du fichier est une empreinte SHA-256 de la clé familiale.
- La **fusion** utilise le même code dans l'appli et dans le serveur :
  - Les séances sont fusionnées par identifiant (`chemin|date`).
  - Les suppressions laissent une trace : `supprimes` pour les séances, `profilsSupprimes` pour les enfants.
  - Pour les réglages, la modification la plus récente l'emporte, grâce à des dates de modification (`maj`) comparées à un « état de référence » enregistré en local.
  - La mission du jour et le total des missions sont recalculés à partir des séances.
- `FUS_VERSION` vaut actuellement **4** (depuis la 3.4.0, qui ajoute la liste `francais.seances`). Il faut l'augmenter et **redéployer le serveur** dès qu'une nouvelle liste de séances apparaît, ou que la logique de fusion change.
- **Tous les jeux du module Français partagent la même liste `francais.seances`** : chaque séance porte le nom de son jeu (`jeu: 'sv'` pour sujet et verbe). Les prochains jeux de français n'auront donc pas besoin d'un nouveau `FUS_VERSION`.
- Si l'appli est plus récente que le serveur, rien n'est perdu sur l'appareil : seules les séances des nouvelles listes ne passent pas d'un appareil à l'autre, et la carte Synchronisation affiche un avertissement (`sync.serveurAncien`, comparé à `FUS_VERSION`).
- Le **code d'appairage** commence par `EM1.`. Il contient l'adresse et la clé familiale. Il ne doit jamais être partagé hors de la famille.
- **Piège déjà rencontré** : la fusion ne recopie pas les objets vides. `completer()` doit donc recréer toutes les sous-structures (par exemple `maternelle.vus`, `nivExo`, `francais.demo`) au démarrage et après chaque synchronisation.

### La version de test

- Elle est générée à partir de `index.html` :
  - les clés de stockage sont distinctes (`ecole-maison-TEST-…`) ;
  - un bandeau orange s'affiche en haut ;
  - il n'y a pas de service worker.
- Le bouton « Outils » propose :
  - de créer 4 enfants d'exemple (GS, CP, CE2, CM1), avec le code parents 0000 ;
  - de remettre les démos à zéro ;
  - de tout effacer.
- Elle est produite par le script `generer-test.py` (`python3 generer-test.py index.html test/index.html`). Il change les clés de stockage, coupe la synchronisation et le service worker, et ajoute le bandeau et le bouton « Outils ». Les enfants d'exemple CE2 et CM1 ont des lectures chronométrées pour voir le graphique, et 4 séances de « Sujet et verbe » avec quelques erreurs pour voir le suivi du français. Leur démo de français n'est pas marquée comme vue : elle se lance au premier jeu. Le bandeau est fixé en haut de l'écran (position fixe et marge haute ajoutée), pour s'afficher correctement aussi sur écran large.

## 3. Profils et accès

- Au premier lancement, un écran de bienvenue permet de créer les enfants : prénom, classe de la GS au CM2, et animal. On choisit ensuite le code parents. Le même écran permet de rejoindre une famille existante avec un code d'appairage.
- **Le code parents** comporte 4 chiffres et n'est pas stocké en clair. Après 3 erreurs, il faut attendre 30 secondes. En cas d'oubli, on le récupère grâce à l'adresse mail enregistrée.
- **Le code enfant** est facultatif. Il est stocké en clair et visible dans le suivi des parents.
- **Il n'y a qu'une seule entrée côté parents** : le bouton « Suivi des parents », sur l'écran des profils. On y trouve :
  - la vue d'ensemble des enfants ;
  - « Ajouter un enfant » ;
  - « ⚙️ Réglages de la famille » : adresse mail, synchronisation, sauvegarde complète en JSON, code parents ;
  - sur chaque fiche enfant :
    - « Modifier » : prénom, classe, animal, suppression ;
    - « Suivi détaillé » ;
    - « Réglages » : bilan mail, CSV, gestion des séances avec poubelle, mission, seuils, niveaux, effacement d'historique, suppression du profil.
- **Les avatars** :
  - ce sont des emojis, sauf trois dessins SVG maison : 🦛 l'hippopotame lavande au grand sourire (sans dents depuis la 3.3.1), 🐘 l'éléphant gris, et 🪿 l'oie blanche à l'écharpe rouge ;
  - l'enfant choisit son animal dans une grille de 17 animaux.

## 4. Modules et activités disponibles selon la classe

| Classe | Modules |
|---|---|
| GS | Maternelle, Anglais |
| CP | Maternelle, Lecture flash, Anglais |
| CE1 à CM2 | Tables, Arbre à calculs, Fractions, Lecture à voix haute, Lecture flash, Français, Anglais |

### Les modules pour les enfants qui lisent

- **Tables** : barème selon la vitesse ; une table ratée revient en entier en fin de série ; suivi des calculs « fragiles ».
- **Arbre à calculs** : 8 niveaux, qui s'adaptent tout seuls. Il sert de **récompense de la mission du jour**. Il diagnostique les erreurs : retenue oubliée, résultats de branches collés, etc.
- **Fractions** : 4 niveaux. Les pièges proposés : inverse, complément, colorié comparé au blanc, parts inégales.
- **Lecture à voix haute** :
  - **chronométrée** : mots correctement lus par minute (MCLM), objectif personnel, avis de l'adulte sur la fluidité ;
  - **guidée** : le texte s'éclaire au bon rythme, avec une vitesse ajustée selon l'avis de l'adulte ;
  - option « groupes de sens » ;
  - 30 textes (15 de niveau CE2, 15 de niveau CM1 : récits, contes et documentaires) plus 6 énigmes mathématiques. Les identifiants des textes (`ce2-…`, `cm1-…`) ne doivent jamais changer, car les séances y font référence ;
  - bouton **« 🎲 Un texte au hasard »** (depuis la 3.3.2) : il choisit, dans la classe de textes affichée, parmi les textes les moins lus (lectures chronométrées et guidées confondues), sans reprendre le dernier lu ; les énigmes sont exclues du tirage. Il lance la lecture dans le mode choisi (chronométrée ou guidée). Aucune donnée nouvelle n'est stockée : tout est recalculé à partir des séances ;
  - dans la liste, les textes sont affichés avant les énigmes, avec la mention « pas encore lu » pour ceux qui n'ont jamais été lus ;
  - **graphique de suivi** : échelle resserrée autour des lectures (elle ne part pas de 0), lignes pointillées des niveaux attendus pour la classe (`REPERES` : début, milieu, fin d'année ; début = attendu de fin de la classe précédente, milieu estimé). Une lecture invraisemblable (plus de 250, ou plus du double de l'attendu de fin d'année) est posée en haut en rouge, avec sa valeur, sans écraser la courbe.
- **Lecture flash** : 6 niveaux (mots outils, mots fréquents, mots de 2-3 syllabes, groupes de 2-3 mots, groupes de 3-4 mots, groupes plus longs de 6 mots au maximum).
  - Le temps d'affichage s'adapte : ×0,93 si le mot est lu, ×1,3 s'il ne l'est pas. Cela vise environ 78 % de mots lus.
  - Le niveau monte quand le temps de base descend à 0,6 s, au plus une fois par série. Les mots restants de la série passent alors au nouveau niveau.
  - Le niveau redescend d'un cran après une série complète sous 50 %.
  - Migration 3.3.0 (drapeau `flash.echelle = 2` dans `completer()`) : l'ancien niveau 5 devient le nouveau niveau 5, avec un temps remonté à 1,1 s au minimum.
- **Anglais** :
  - 5 niveaux, avec un **mode non-lecteur pour la GS et le CP** : consignes dites en français, démo animée, deuxième essai, séries de 6, niveau maximum 2 ;
  - un imagier par thèmes illustrés ;
  - la famille dessinée en pied.

### Le module Français (depuis la 3.4.0)

- Bouton **« ✏️ Français »** sur l'accueil, du CE1 au CM2. Il ouvre un menu de jeux (écran `s-fr-menu`, liste `FR_JEUX`), prêt à accueillir les jeux suivants.
- Données : `francais = { niveaux:{ sv }, demo:{ g, m }, seances:[] }`, créées par `completer()`. Une séance : `{ date, jeu:'sv', niveauDepart, niveauFin, complet, items, valideMission }`. Un item : `{ p (identifiant de phrase), niv, ok, v1, s1, errs, vc/ev, sc/es }` (`v1`/`s1` : verbe/sujet trouvé du premier coup ; `vc`/`sc` : mots touchés à la première erreur ; `ev`/`es` : codes d'erreur).
- **Premier jeu : 🔎 Sujet et verbe** (écran `s-francais`) :
  - une phrase s'affiche en étiquettes ; l'enfant touche d'abord **le verbe conjugué** (il devient rouge et souligné), puis **le sujet de ce verbe** (souligné en bleu) ; une **flèche** relie alors le sujet au verbe ;
  - **séries de 8 phrases**, jamais deux fois la même ; les phrases les moins vues passent en premier. Une phrase est réussie si le verbe **et** le sujet sont trouvés du premier coup ;
  - **🔊** lit la phrase à voix haute, pour que la lecture lente ne bloque pas la grammaire ;
  - **deuxième essai avec une astuce** dite à voix haute : pour le verbe, « Change le temps » (la phrase est montrée et dite « Avant », « Aujourd'hui » ou « Demain », le verbe changé surligné) ; pour le sujet, la question « Qui est-ce qui… ? » ou « Qu'est-ce qui… ? ». Un conseil s'ajoute selon l'erreur (« ne » et « pas » ne font pas partie du verbe, etc.). Après deux erreurs, la bonne réponse est montrée : pour le verbe, on passe ensuite au sujet ; pour le sujet, un bouton « Suivant » apparaît ;
  - **démo animée avec la main 👆** : elle se lance seule la première fois en mode étiquettes (niveaux 1 à 3) et la première fois en mode mot par mot (niveaux 4 à 6) ; ensuite, bouton 👀. Lien « Passer la démo ». Les phrases de démo (`SV_DEMO`) ne sont jamais enregistrées ;
  - **6 niveaux** (`SV_NIV`, `SV_MAX = 6`) :
    1. phrases courtes, sujet = prénom, il ou elle, verbe au présent juste après ;
    2. sujet = groupe de plusieurs mots ;
    3. complément en début de phrase ; nous, vous, ils ; imparfait et futur ;
    4. **mot par mot** : sujet éloigné du verbe, négation, pronom complément devant le verbe ;
    5. sujet après le verbe, passé composé (verbe en deux mots), piège de l'infinitif ;
    6. deux sujets pour un verbe, deux verbes conjugués, sujet avec « qui » (le sujet du verbe principal est tout le groupe : « le garçon qui court »).
  - **Aide dégressive** : aux niveaux 1 à 3, chaque groupe de mots est une seule étiquette (pas seulement le sujet, pour ne pas le désigner) ; aux niveaux 4 à 6, chaque mot est séparé, l'enfant touche tous les mots puis « ✓ Valider ». Les mots élidés (L', n', d', jusqu'…) sont des mots à part, collés au suivant ;
  - **niveau de départ** (`NIV_DEF.francais`) : CE1 → 1, CE2 → 2, CM1 → 3, CM2 → 4, réglable dans les réglages de la fiche enfant ;
  - **changement de niveau en fin de série complète** : il monte avec au moins 7 phrases sur 8 réussies du premier coup, il descend avec 4 ou moins ; confettis et formulation neutre. Une série arrêtée ne change pas le niveau ;
  - **diagnostic des erreurs** (`ERR_FR`) : complément pris pour le sujet, sujet incomplet, seulement les mots les plus proches du verbe (« voisins » au lieu de « le chien des voisins »), infinitif pris pour le verbe, pronom complément pris pour le sujet, passé composé à moitié, un seul des deux verbes, « ne… pas » pris avec le verbe, autre mot pris pour le verbe ou pour le sujet, mots en trop. Le suivi résume en clair les erreurs fréquentes (`RESUME_FR`), par exemple « En résumé, Inès confond souvent le complément de phrase avec le sujet ».
- **Banque de phrases** (`SV_SRC`) : 180 phrases écrites à la main, 30 par niveau, avec une écriture annotée : `[ ]` sujet du verbe interrogé, `( )` mots qui complètent le nom dans le sujet, `{ }` verbe conjugué (`{! }` = verbe dont on cherche le sujet s'il y en a deux), `< >` complément de phrase, `~` pronom complément, `_` infinitif, `|` séparation des étiquettes (niveaux 1 à 3). Chaque phrase a aussi le verbe à deux autres temps (`av:`, `auj:`, `dem:`, « + » entre deux verbes ; jamais un « ne » devant une voyelle) et la question qui aide à trouver le sujet. **Les identifiants `sv1-01` à `sv6-30` ne doivent jamais changer** (les séances y font référence) : pour ajouter des phrases, les mettre à la fin de leur niveau.
- Suivi : onglet « Français » dans « Mes progrès » (courbe, verbe et sujet du premier coup, réussite par niveau, origine des erreurs avec résumé, dernières erreurs avec la phrase corrigée), ligne dans la vue d'ensemble des parents, section dans le bilan mail et dans le CSV, séances supprimables à la poubelle, bouton « Français » dans « Effacer un historique » (les niveaux sont gardés).
- Mission du jour : étape « Français » à cocher par les parents (pas cochée par défaut). Seuil par défaut : 6 phrases sur 8 réussies du premier coup (4 à 7 possibles).

### Le module Maternelle

- **Trois portes**, chacune ouvrant une page de jeux. **Chaque jeu a son propre niveau** (de 1 à 4) et ses séances comptent **6 questions du même jeu**.
  - 🍬 **Les nombres** : chiffre et bonbons, j'écoute et je trouve, les formes (avec des pièges couleur et forme dès le niveau 3, et des formes tournées au niveau 4), grand ou petit, combien de bonbons, le bocal, où y en a-t-il le plus, les suites de couleurs, remplir la boîte, du plus petit au plus grand.
  - 👂 **Les sons** : tambour des syllabes, lettres, mon prénom (« Cherche le prénom Paul » au niveau 3 et plus), rimes, premier son.
  - 🦁 **Les mots** : trouve l'image, où est le chat, les couleurs, l'intrus (la catégorie n'est plus nommée à partir du niveau 3), les devinettes.
- **Démo animée** avec la main 👆 : elle se lance toute seule aux niveaux 1 et 2 du jeu. Ensuite, le bouton 👀 permet de la revoir.
- Un jeu se **débloque** quand un jeu de la même porte atteint le niveau requis.
- **Le niveau d'un jeu** :
  - il monte après 4 réussites d'affilée ;
  - il descend après 2 échecs d'affilée, ou après une série terminée avec 2 étoiles ou moins.
- Chaque question laisse un deuxième essai. Après deux erreurs, la main montre la bonne réponse.
- Une même question ne revient pas deux fois dans une série.

### La mission du jour

- Elle est configurable par enfant. Par défaut, elle comprend tables, fractions, lecture et lecture flash, chacune avec un seuil de réussite. L'anglais et le français peuvent être ajoutés.
- Une étape ne compte qu'avec une séance terminée et réussie.
- Pour les tables, il faut au moins 5 calculs des tables de 2 à 9.
- Pour la lecture chronométrée, il faut au moins 85 % de la moyenne des 5 dernières lectures.
- Pour le français, il faut une série complète de 8 phrases avec au moins 6 phrases réussies du premier coup (seuil réglable).
- La mission n'est active que si le module Arbre est disponible pour la classe de l'enfant.

## 5. Conventions à respecter

- **Pas de `confirm()` ni d'`alert()`** : ces fenêtres sont bloquées dans certains lecteurs. Les actions importantes se confirment en **deux touches** avec `confirmer()`.
- **La voix française** :
  - `parlerFr(texte, id, texteAffiché)` ; le texte affiché va dans `mt-st`, ou dans `fr-st` sur l'écran du français ;
  - les mots isolés sont dits dans des énoncés séparés (`q.parts`, `parlerSuite`) ;
  - le dictionnaire `ORAL_FR` corrige les mots mal prononcés (bus → « busse ») ;
  - les noms de lettres sont dits avec des homophones (`LETTRE_NOM` : M = « aime », N = « haine »…) ;
  - jamais de « -t-il » à l'oral ;
  - une phrase n'en coupe jamais une autre, sauf sur une action de l'enfant.
- **Les enfants qui ne lisent pas (GS, CP)** : tout est dit à voix haute, sans aucun bouton à lire.
- **Les changements de niveau** sont fêtés avec des confettis (`feteNiveau()`), sauf si l'appareil est réglé pour réduire les animations.
- **Les formulations sont neutres** : par exemple « Nouveau niveau atteint », jamais « Tu es montée ».
- **Les contenus de l'appli ne parlent d'aucune famille** : prénoms inventés et variés dans les phrases (Inès, Malo, Nora…), clins d'œil aux animaux de l'appli (hippopotame, éléphant, oie).
- **On ne casse jamais les données existantes** :
  - toute nouvelle structure passe par `completer()` ou `missionDe()` ;
  - les anciennes données doivent toujours rester lisibles.
- **Si on change `FLASH_MAX` ou `SV_MAX`**, changer aussi la limite écrite en dur dans `completer()` : `FLASH` et `SV_NIV` n'existent pas encore quand `completer()` s'exécute au démarrage.
- **Avant de livrer** :
  - tester dans un vrai navigateur (Playwright, avec une voix simulée) ;
  - livrer le zip de déploiement et la version de test ;
  - repérer les nouveautés dans `APP_VERSION` et `sw.js`.

## 6. Procédure de déploiement

1. **Seulement si `FUS_VERSION` a changé** (c'est le cas pour la 3.4.0 : 3 → 4), mettre à jour le serveur Google :
   - coller le nouveau code ;
   - Déployer, puis Gérer les déploiements, crayon, **Nouvelle version**. L'adresse `/exec` ne change pas.
2. Redéposer `index.html` et `sw.js` sur GitHub.
3. Sur chaque appareil, fermer puis rouvrir l'appli, et vérifier le numéro de version. Sur ordinateur, faire Ctrl + F5.

## 7. Prochaines étapes

**Programmes en vigueur (vérifiés en décembre 2026)** :

- Français : programmes 2024-2025, appliqués au CE2 depuis la rentrée 2025 et au CM1 depuis la rentrée 2025. Conjugaison attendue au CE2 : présent, imparfait, futur et passé composé d'être, avoir, des verbes du 1er groupe et de 8 verbes irréguliers (faire, aller, dire, venir, pouvoir, voir, vouloir, prendre). Au CM1, on y ajoute le 2e groupe (finir).
- Histoire-géographie : nouveau programme (BO n° 22 du 28 mai 2026) au CM1 depuis la rentrée 2026 (histoire : vie quotidienne au Moyen Âge, monarchie aux XVIe-XVIIe siècles, explorations et conquêtes, 1789 ; géographie : se nourrir, les inégalités, se déplacer, Internet). Au CE2, l'ancien « Questionner le monde » reste en vigueur en 2026-2027 ; le nouveau programme y arrive en 2027-2028.

**Le module « Français »**, un jeu par version, dans cet ordre :

1. ~~sujet et verbe~~ (fait en 3.4.0) ;
2. conjugaison (présent, futur, imparfait, passé composé), avec un réglage parents « temps vus en classe » ;
3. mots de la semaine : les parents tapent la liste, l'appli la dicte, les mots ratés reviennent ;
4. histoire CM1 (frise et vocabulaire), puis géographie (carte), et un petit socle CE2 (5 grandes périodes, continents et océans, points cardinaux) ;
5. homophones (a/à, et/est, son/sont, on/ont, ces/ses) et accords ;
6. nature des mots ; mots invariables.

Chaque thème est un jeu à part, avec son niveau, sa démo et son suivi, et peut entrer dans la mission du jour. Les jeux de français utilisent la liste `francais.seances` (champ `jeu`) ; l'histoire-géo aura sa propre liste, donc un nouveau `FUS_VERSION`.

**À faire aussi :**

- les retours de la famille amie sur la maternelle ;
- éventuellement, dessiner en portrait le dauphin, la tortue et le hibou.

**À garder en tête si l'appli est un jour diffusée largement :**

- intégrer la police d'écriture (aujourd'hui chargée depuis Google Fonts) ;
- ajouter une page confidentialité et mentions légales ;
- chaque famille utilise son propre serveur Google ;
- l'usage en classe serait un cadre à étudier à part.
