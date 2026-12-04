# Atelier PDF — conventions

Contrat architectural persistant. À lire avant toute modification.

## Forme

Un seul fichier, `atelier-pdf.html` : HTML, CSS et JS en ligne, aucune étape de build, aucun npm. `index.html` n'est qu'un redirecteur pour GitHub Pages. `fonts/` : Liberation Sans Narrow, jumeau métrique d'Arial Narrow absent des CDN, fichiers TTF d'origine non modifiés (GPL v2 avec exception de police, licences jointes ; sources sur github.com/liberationfonts/liberation-sans-narrow), servis depuis l'adresse publiée, donc pas depuis `file://`. `sw.js`, facultatif, ne sert que l'adresse publiée (pas `file://`) : il garde l'application, réseau d'abord, et les bibliothèques de `cdn.jsdelivr.net`, cache d'abord, celles chargées à la demande à leur premier usage ; le reste passe au réseau sans cache. Toutes les apps du compte partagent l'origine `ninjathune-human.github.io`, donc le même stockage : le cache s'appelle `atelier-pdf::` suivi de `VERSION`, et l'activation ne supprime que les anciens caches de cette app (préfixe `atelier-pdf::`, plus les anciens noms listés dans `OLD`), jamais ceux des autres. Changer `VERSION` dans `sw.js` à chaque changement de version d'une bibliothèque ou de la liste `CORE`. Installation : `manifest.json` (départ sur `./atelier-pdf.html`, `index.html` ne faisant que rediriger) et `icons/` (192, 512, et 180 plein cadre pour iOS), même marque que la bannière ; `<meta name="theme-color">` suit le thème dans `setTheme`. Un refus d'enregistrement (aperçu iOS limité à ses domaines, « Job rejected for non app-bound domain », navigation privée) est attendu et reste silencieux.

Bibliothèques chargées par CDN à l'exécution, toutes à version figée (le service worker garde une adresse pour toujours) : pdf-lib 1.17.1 et pdf.js 3.11.174 en balise `<script>` UMD, qpdf-wasm 0.3.1 et tesseract.js 5.1.1 par `import()` dynamique à la demande. Tout script du CDN porte `crossorigin="anonymous"` (`el.crossOrigin` pour ceux ajoutés à la demande) : sans lui, la réponse est opaque et Chrome la compte environ 7 Mo dans le quota. JSZip 3.10.1 à la demande pour Word en PDF et PDF en Word. @pdf-lib/fontkit 1.1.1 à la demande pour Word en PDF et pour les polices intégrées du texte de l'éditeur (`loadFontkit`). Le module ESM de tesseract.js n'a qu'un export par défaut : `createWorker` se prend sur `default`. Un `import()` échoué est mémorisé par le navigateur pour son adresse : `loadTesseract` oublie la promesse rejetée et ajoute `?r=n` au nouvel essai.

## Modèle de données

Tableau `pages[]`, un objet par page :

```
{ id, srcId, srcIndex, mediaBox, baseRotation, crop, blank, annots:[], rotation, ocr }
```

`mediaBox` porte en réalité la **CropBox** de la page, avec repli sur la MediaBox si elle est absente. C'est impératif : pdf.js rend la CropBox, et un modèle calé sur la MediaBox décale vignettes, recadrage et annotations sur tout PDF où les deux diffèrent, ce qui est courant sur les exports CAO.

`baseRotation` est la rotation déjà inscrite dans le fichier source. L'orientation affichée vaut `baseRotation + rotation`, et se calcule par `pageDeg(pg)`.

`sources` est une `Map(srcId → {bytes, jsdoc, libdoc})`, ce qui permet la fusion multi-fichiers. Toutes les transformations sont conservées en état et appliquées uniquement à l'export : le modèle est non destructif.

Une image ajoutée est convertie en PDF d'une page au moment de l'ajout, puis traitée comme n'importe quelle source. Aucune branche spécifique aux images en aval.

## Orientation

`renderPage()` force `rotation:0` : le repère de stockage est toujours celui de la page non tournée. L'affichage, lui, applique `pageDeg(pg)`.

- Grille : la vignette pivote, le conteneur intérieur échange ses dimensions pour ne pas déborder de sa case.
- Annotation : la scène entière pivote via un conteneur dédié, et `evtUV` (par `stageXY`, position en pixels d'affichage, que la pipette emploie aussi) ramène le pointeur dans le repère de stockage en annulant d'abord l'échelle du zoom, puis la rotation. L'ordre importe peu, la mise à l'échelle étant uniforme, mais l'oubli de l'échelle décale le tracé proportionnellement à la distance au centre.
- Recadrage : la modale affiche encore la page non tournée. Incohérence connue, non résolue.

Une annotation texte mémorise dans `rot` l'orientation d'affichage au moment de la saisie, et se dessine avec la rotation inverse autour de son ancre. Elle reste donc solidaire du papier. Les conventions d'angle s'inversent entre l'écran, en y vers le bas, et le format PDF, en y vers le haut : les décalages de ligne d'un texte multiligne doivent subir la même rotation que le texte, sans quoi les lignes s'empilent selon l'axe vertical de la page.

## Convention de coordonnées

Annotations, mots OCR et zones de rédaction sont stockés en coordonnées normalisées `u,v` de 0 à 1, relatives au `mediaBox` d'origine, en espace non tourné. `renderPage()` force systématiquement `rotation:0` : tous les outils interactifs travaillent dans ce repère canonique.

`pg.rotation` est un pur indicateur d'affichage (`/Rotate`), orthogonal aux coordonnées de contenu. Recadrer ou pivoter n'oblige jamais à recalculer les annotations.

## Chemins d'export

`buildPdf(list)` est la source unique : l'export complet et l'extraction d'une sélection l'appellent avec des listes différentes. La compression a son propre chemin, rasterisé.

`drawAnnots` et `drawOcrLayer` prennent un paramètre `offset` pour repositionner le contenu quand une page est rastérisée dans une page plus petite (compression, rédaction) par rapport à l'export normal. Un bug réel de positionnement sur des pages recadrées puis compressées a été corrigé à ce niveau.

Masque : un seul outil, noir ou blanc (blanc par défaut), destructif au niveau du pixel à l'export. Couche la plus basse : `maskFirst(annots)` donne l'ordre de dessin, masques d'abord (`isMask` : `redact` et l'ancien `white`), sans toucher au tableau ; il sert à l'éditeur, à la vignette, à `drawAnnots` et à `hitIndex`, qui teste donc le masque en dernier. `hitIndex(p, true)` ignore les masques : l'outil Texte écrit dessus. L'ancien outil de correction (masque blanc cosmétique suivi d'un texte) a été retiré à la demande ; les annotations `white` déjà présentes restent rendues et exportées.

## Vue de l'éditeur d'annotation

Zoom et déplacement sont purement visuels, portés par une transformation sur la scène. Aucune coordonnée stockée n'est touchée. Le canevas est regénéré par pdf.js à la définition correspondant au zoom, avec temporisation, jeton d'annulation en cas de changement de page, et plafond à 4200 px de grand côté pour tenir dans la mémoire d'un iPad.

Les vignettes sont rendues au fil du défilement : `thumbIO`, un `IntersectionObserver` à un écran de marge, lance `renderThumb` à l'approche de chaque carte ; `renderGrid` le déconnecte avant de reconstruire, et `refreshCard` ignore une carte jamais affichée. Une vignette pas encore rendue n'a pas de `.thumbrot` : `paintFind` la marquera au rendu. Elles sont rendues sur-échantillonnées, taille de case multipliée par la densité d'écran : c'est la réduction opérée par le navigateur qui lisse les traits fins des plans.

## Apparence

Le mode clair est l'état par défaut. Le mode sombre s'active par l'attribut `data-theme="dark"` sur la racine, jamais par `prefers-color-scheme`. Le choix est mémorisé dans le stockage local, lecture et écriture enveloppées car certains contextes le refusent.

Les éléments posés sur le papier — poignées de recadrage, cadre de rognage, sélection d'annotation — utilisent `--paper-accent`, volontairement non redéfini en apparence sombre : une page PDF reste blanche.

## Interface : règles de conduite

**Pas de mode.** L'outil est un éditeur. Déverrouiller n'est pas un onglet mais une modale du menu Modifier, comme Reconnaissance de texte (menu Convertir) et Compresser. Barre : menu Modifier, bouton direct Éditer (`btnAnnot`, ouvre l'éditeur, pas de chevron puisqu'il ne déplie rien), menu Convertir. Ne pas réintroduire de sélecteur de mode.

**Jamais de boîte système.** `alert()` et `confirm()` sont proscrits. Tout message passe par `notify(message, {kind, action})` : zone discrète, non bloquante, annoncée aux lecteurs d'écran, au-dessus des modales. Chaque message d'erreur dit ce qui s'est passé et ce qu'il est possible de faire.

**Annuler plutôt que confirmer.** Une action réversible ne se confirme pas : elle s'exécute et `notify` propose « Annuler ». La suppression de pages prend un instantané de l'ordre et de la sélection ; les objets de page étant conservés par référence, l'annulation restitue tout, annotations et OCR compris. On ne confirme que l'irréversible.

**Historique de l'éditeur.** Toute modification d'annotation passe d'abord par `checkpoint()`, qui empile un instantané de `pg.annots` (pile `u`, rétablissements `r`, par page dans la `WeakMap` `anHist`, 100 pas). `cloneAnnot` copie les structures mais partage les chaînes : une image en data URL n'est jamais dupliquée. Une clé (`'w'+i`, `'s'+i`) regroupe les réglages continus d'un même objet en un seul pas, remise à zéro à l'évènement `change`. Déplacement et poignées : l'instantané est reconstruit au relâcher depuis `anDrag.orig`, et seulement s'il y a eu mouvement. Recadrage d'objet : instantané pris dans `startObjCrop`, empilé à la validation si le cadre a changé. Toute nouvelle commande qui modifie une annotation appelle `checkpoint()` avant.

**Toujours une issue.** Une commande lancée sans ce qu'elle requiert, une extraction sans sélection par exemple, affiche un message, jamais un silence. Un état vide porte l'action qui le remplit.

**Barres.** Trois hauteurs de commande, `--h-sm` 32 px, `--h-md` 36 px, `--h-lg` 44 px, portées à 40, 44 et 48 px au doigt. Texte de 14 px dans 36 px : c'est cette proportion qui rend les boutons justes. Deux graisses : 500 pour ce qui agit, 400 en gris pour ce qui étiquette.

**Échelle typographique.** Six crans d'interface, 11, 12, 13, 14, 15 et 17 px, en rem. Police Geist (variable, @fontsource-variable 5.3.0) pour tout ; Geist Mono réservée aux numéros de page, aux étiquettes en capitales et aux légendes numérotées. Les compteurs restent en Geist à chiffres tabulaires.

**Propriétés logiques.** `margin-inline-start` et consorts, jamais `margin-left`. Le fichier n'en contient plus aucune.

**Quitter sans perdre.** Le travail ne vit qu'en mémoire : `beforeunload` demande confirmation quand `printSig()` diffère de `savedSig`, pris à l'ouverture d'un document et à chaque enregistrement. Safari d'iPad et d'iPhone ignore cette demande.

**Clavier et lecteurs d'écran.** Chaque carte de page porte `aria-label` « Page n ». Alt + ← ou → déplace la sélection, ou la page qui a le focus, d'un rang (`movePagesBy`) : équivalent clavier du glisser, le focus reste sur la page déplacée. Les zones défilantes d'une fenêtre portent `overscroll-behavior: contain` ; boutons, liens, libellés et champs portent `touch-action: manipulation`.

**Typographie française.** Dans tout texte d'interface (HTML, chaînes JS, fiches `HELP`, `MODE-EMPLOI.md`) : espace insécable (U+00A0) avant « : », espace fine insécable (U+202F) avant ; ! ? et %, et à l'intérieur des guillemets « ». Les caractères sont écrits tels quels dans la source : chercher avec `\s` plutôt qu'une espace. Nombres affichés par `Intl.NumberFormat('fr-FR')` (`fmtSize` : « 1,5 Mo »). Texte indicatif d'un champ terminé par « … ».

**Préférences système.** `prefers-reduced-transparency`, `prefers-contrast` et `prefers-reduced-motion` sont traités. Toute nouvelle surface en verre doit s'ajouter aux trois blocs.

**Raccourcis et saisie.** `typingInAnnot()` couvre tout champ de saisie (zone de texte, champ autre que bouton, case, curseur), pas une liste d'identifiants. Les flèches et Page précédente / suivante changent de page par `anGo`, sauf sur le curseur d'épaisseur. Un raccourci à touche unique s'efface dès que le focus est dans un champ, sinon il avale la frappe. `typingInAnnot()` sert de garde dans l'éditeur d'annotation. Focus de la saisie de texte : jamais après un délai, Safari n'ouvre alors pas le clavier ; `focusText()` tout de suite à la souris, au `pointerup` pour le doigt et le Pencil (`anTouchDown`, `anFocusOnUp`).

## Recherche

Marquage des pages : `markFindCard` pose `data-find` (nombre d'occurrences) sur la carte, `grid.dataset.finding` estompe les autres ; `clearFindMarks` à chaque nouvelle recherche, `renderGrid` réapplique. Le filtre sélectionne : `selectFound` met la sélection sur les pages trouvées à la fin de chaque balayage (aucune si rien n'est trouvé), après avoir gardé la sélection d'avant dans `findSelBase` ; `restoreSelection` la rend quand le champ se vide. Une page trouvée et sélectionnée garde son jaune, la pastille noire dit la sélection. Dans l'éditeur, filtre de navigation : tant que `findHits` n'est pas vide, `anStep` ne mène qu'aux pages trouvées, `updateAnNav` compte parmi elles et teinte le sélecteur (`data-filter`). Occurrence courante : `findCur={pgId,h}` (h, l'objet même de `findHits`), remis à zéro par chaque recherche ; `occOf(pg)` donne les occurrences visibles dans la zone conservée, triées en ordre de lecture ; `stepOcc(back)`, appelé par Entrée et Maj + Entrée dans `anFindIn`, boucle sur les pages de l'éditeur et recentre la vue agrandie. `findPulse` fait rebondir les occurrences une seule fois, à l'arrivée sur la page ou au résultat d'une recherche, jamais à chaque rendu.

Les résultats vivent dans `findHits`, table indexée par identifiant de page, hors du modèle : ils ne partent jamais à l'export. Sources interrogées : couche de texte pdf.js, puis mots OCR. Position déduite au prorata des caractères dans chaque fragment. Un jeton d'annulation abandonne un balayage dès la frappe suivante. Les deux champs, grille et annotation, partagent un seul terme.

## Images

**Jamais d'URL d'objet.** Une image chargée depuis `createObjectURL` teinte le canevas quand la page est ouverte depuis le disque, dont l'origine est opaque, et `toDataURL` lève alors une erreur de sécurité. Lire par `FileReader` en data URL, via `readDataUrl` et `decodeImage`.

Une image insérée dans l'éditeur est une annotation de type `image`, stockée en data URL dans le modèle, réduite à 1600 px de grand côté, PNG conservé pour la transparence. Un JPEG ou un PNG déjà sous ce seuil est gardé tel quel. Comme le texte, elle mémorise l'orientation d'affichage à la pose. pdf-lib faisant pivoter autour de l'origine de dessin, l'origine change de coin selon le quart de tour : table dans `drawAnnots`, devenue asynchrone.

## Impression

Pas de fenêtre propre : Imprimer (`doPrint`, aussi `Ctrl` ou `Cmd` + `P`) ouvre directement l'impression du système, où se choisissent imprimante, pilote et pages (une page du document par feuille, donc numéros de la grille). Une seule source, `buildPdf(pages)`, comme l'enregistrement : les pages sont rendues par pdf.js en JPEG de 3000 px de grand côté (`PRINT_PX`) dans `#printSheet`, enfant direct du corps, invisible à l'écran. La classe `printing` sur le corps, posée juste avant `window.print()`, masque tout le reste en `@media print` ; sans elle, l'impression du navigateur reste celle de l'interface. Les pages préparées restent valides tant que `printSig()` (pages, rotations, recadrages, annotations) ne change pas : l'impression suivante part alors pendant le geste. Safari d'iPad et d'iPhone (`IOS`) n'ouvre l'impression que dans un geste : après une préparation, `notify` propose l'action Imprimer ; ailleurs, l'impression s'ouvre seule. Exception assumée à la règle des URL d'objet : ces images ne sont jamais redessinées dans un canevas. `clearPrint` les libère à l'ouverture d'un document.

## Documents protégés

`currentBytes` conserve les octets du document ouvert. Indispensable : quand pdf.js refuse un PDF faute de mot de passe, aucune source n'est enregistrée, et le déverrouillage n'aurait rien à traiter.

## Ajout de pages

Un seul chemin de lecture, `fileToPdf` : image en page (`imageToPdfBytes`), Word composé par `WordConvert` (bêta), PDF tel quel. Il sert à l'accueil (`onFile`, le premier fichier déposé ouvre la session, les suivants passent par l'ajout), au dépôt sur un document ouvert, à Modifier › Ajouter et à Convertir › Word en PDF, qui appellent tous `addFiles`. Les échecs passent par `readFailMsg`.

En deux temps : chargement et prévisualisation, puis insertion des seules pages cochées, toutes cochées par défaut. Vignettes rendues séquentiellement. Les sources entièrement écartées sont retirées de `sources` à la fermeture.

## PDF en Word (bêta)

Module isolé `PdfToWord`, appelé par Convertir › PDF en Word, qui partage la fenêtre de la reconnaissance (`openOcr(mode)`, `ocrMode`, textes dans `OCR_TEXT`) et écrit le .docx lui-même avec JSZip (chargé à la demande, même adresse que pour Word en PDF). Choix de conception : copie modifiable, pas copie fidèle.

- **Repère.** Chaque page est rendue dans son orientation d'affichage (`pageDeg`), limitée à son recadrage, à 220 dpi plafonnés à 3000 px ; tout se mesure en pixels de ce rendu (`R.s` pixels par point) puis s'écrit en points.
- **Texte.** PDF natif : `getTextContent`, puis `getOperatorList` pour charger les polices et lire leur vrai nom dans `commonObjs` (`fontInfo` : préfixe de sous-ensemble retiré, clones métriques ramenés à Arial, Times New Roman, Courier New, Calibri, Cambria ; gras et italique par le nom). Moins de 10 caractères : page numérisée, reconnaissance en mode 3, essai des deux autres quarts de tour si le texte paraît couché, puis passage en mode 11 qui ajoute les mots isolés manqués. Corps d'un mot reconnu : hauteur rapportée à ses lettres (ascendantes 0,73, x 0,53, descendantes 0,21). Gras d'un scan : par ligne, quand 60 % des mots ont des fûts 1,3 fois plus épais que la médiane de la page.
- **Couleur.** Lue sur les pixels de chaque mot contre son fond local (`ringColor`) ; un gris proche de la couleur dominante du texte la rejoint, une couleur franche reste.
- **Lignes et paragraphes.** `rowsOf` regroupe par recouvrement vertical, découpe en segments sur les grands blancs (1,4 cadratin, 0,8 sur une ligne de quatre mots au plus) ; `paragraphsOf` ne recoud une ligne à la précédente que si le premier mot n'y aurait pas tenu (coupure due à la largeur), dans un texte assez large. Un signe sans lettre ni chiffre (tiret, puce, deux-points) n'a pas de hauteur propre : les lignes se forment sans lui, puis il rejoint celle dont il touche un mot et dont il occupe le corps. Scan : puce manquée par la reconnaissance restituée quand une ligne voisine en porte une au même bord et que l'encre est là ; ligne de lettres isolées lues sans assurance (logo) laissée dans l'image. Paragraphe qui chevauche en hauteur le flux déjà posé : zone de texte ancrée à la page, sans habillage (`textBoxXml`) ; jamais de `framePr`, dont l'habillage repousse le flux.
- **Filets et aplats.** `linesOf` sur le rendu (écart au papier 20 sur un scan, 8 en natif) : traits continus, un pixel manquant toléré, horizontaux d'au moins 12 pt ; un trait épais se découpe par couleur (`split` : filet noir au bord d'un aplat gris, fondu de bord écarté par `blend`). Filet : mince, droit, uni (`u`), 30 pt au moins, contrasté (35). Aplat : bandeau traversé de texte clair recousu entre ses deux bords (`share`), uniforme, assez large (60 pt s'il est sombre, sinon la barre d'un A gras). Abords calmes (`sidesH`, `sidesV`) et traits issus d'une image (`pic` : dégradé, aplat non uniforme) écartés. Filets verticaux cherchés hors aplat (`on2`), accrochés à un filet ou au bord d'un aplat ; un liseré entre deux cellules d'un même aplat (`seam`) n'en est pas un ; un filet partiel dans un aplat est cherché de même.
- **Tableaux.** `tablesOf` relie filets et aplats (filet vertical commun, ou même étendue et lignes rangées en colonnes entre eux ; deux grilles distinctes restent séparées). Colonnes sur les filets verticaux, sinon `gapsOf` (blancs que presque aucune ligne ne traverse). Rangées sur les axes des filets et bords des aplats ; sans filet vertical, une par ligne de texte sauf suite de cellule, et les lignes voisines rangées dans les mêmes colonnes le rejoignent (totaux). Cellules fusionnées en largeur (filet absent, texte qui traverse) et en hauteur (grille, filet absent entre deux cellules de même largeur). Écriture : `tableXml` (grille fixe, positions cumulées en vingtièmes de point, marges de cellule nulles, hauteur au moins), `cellXml` (retraits pour placer le texte, alignement dominant de la colonne, sinon géométrie de la cellule) ; un paragraphe d'un point (`tinyPpr`) porte l'écart avant le tableau et ferme la section. Les filets et aplats repris sortent des zones graphiques (`mask`).
- **Scan et tableaux.** `cleanForOcr` : filets effacés, aplats binarisés au demi-contraste du texte, bord compris, avant la lecture ; chaque aplat relu seul en mode 6 (un nombre douteux y est gardé) ; une tache d'encre de la taille d'un mot restée hors des mots relue seule en mode 7, sa boîte étendue à la tache. Corps d'un mot reconnu : hauteur d'encre au demi-contraste (`inkOf`), le flou grossissant la boîte de la reconnaissance ; tailles d'une page regroupées à 8 % près, celles d'un tableau à 15 % de son corps dominant.
- **Zones graphiques.** Encre hors des mots (les mots posés sur un aplat le laissent entier), composantes connexes sur une grille de 1,5 pt, taches de moins de 5 pt et halos de lettres écartés, ombres de bord de numérisation aussi ; découpe avec mots effacés par leur fond local, PNG à papier transparent pour le trait, JPEG pour la photo, ancrées à la page, derrière le texte quand elles en contiennent.
- **Word.** Interligne exact mesuré, ligne de base à 0,78 du pas ; marges de section prises sur le texte seul ; 4 pt de jeu à droite des paragraphes de plusieurs lignes, Word composant parfois plus large. Ordre des éléments de `pPr` et `rPr` conforme au schéma, Word y est strict.
- **Limites assumées.** Colonnes de texte rendues ligne à ligne avec tabulations ; tableau sans aucun filet ni aplat rendu en tabulations ; trames très claires d'un scan perdues ; chiffre isolé parfois manqué par la lecture ; polices d'un scan en Arial ; annotations de l'éditeur non reprises.

## Conversion Word (bêta)

Module isolé `WordConvert`, repris tel quel de `docx-labo.html`, qui reste la page de référence pour mesurer la fidélité : toute évolution du moteur se fait d'abord dans le laboratoire, se mesure, puis se reporte.

**Principe.** Un .docx ne contient pas de pages. Plutôt que de recalculer la mise en page de Word, on relit ses notes : la balise `<w:lastRenderedPageBreak/>` marque où Word a coupé chaque page lors de son dernier enregistrement. docx-preview y coupe si `ignoreLastRenderedPageBreak:false`, contrairement à son réglage par défaut. Les erreurs de composition restent alors confinées à leur page au lieu de s'accumuler.

**Polices.** Chaque famille du document est redéclarée, via l'API FontFace, vers son jumeau métrique : Arimo pour Arial, Tinos pour Times, Carlito pour Calibri. Le navigateur compose ainsi avec exactement le fichier que le PDF intégrera. Format **WOFF uniquement** : le WOFF2 fait planter le sous-ensemblage de fontkit.

**Écriture.** Le navigateur compose, on relit la position de chaque mot par `Range.getClientRects`, et pdf-lib le réécrit en texte vectoriel. Jamais de rastérisation du HTML : elle teinte le canevas sous Safari. Images en data URL, `useBase64URL:true`.

**Pièges déjà rencontrés.**
- Les puces et numéros sont des pseudo-éléments `::before`, invisibles au parcours du texte. Leur contenu relu est **sérialisé** : une tabulation y vaut `\9`, à décoder par `cssUnescape`, sinon « -\ » chevauche le texte.
- Un mot coupé en fin de ligne : le tiret de césure n'existe pas dans le DOM, il faut le redessiner ; et le caractère suivant la coupure renvoie deux rectangles dont l'union le place entre deux lignes. `splitByLine` regroupe par ligne en ne gardant que le rectangle réel de chaque glyphe.
- La composition hors écran se fait par décalage, jamais par `visibility:hidden`, qui s'hérite et ferait ignorer tout le texte.
- docx-preview lit `window.JSZip` à son propre chargement : JSZip doit être chargé avant.

## Rituel de validation

Avant toute livraison, extraire le contenu du `<script type="module">` et lancer `node --check` dessus.

Les fonctions qui déclenchent un téléchargement (exporter, extraire, compresser, déverrouiller) ne fonctionnent pas dans un aperçu en bac à sable. Toujours tester depuis le fichier ouvert directement dans Safari.

Ne jamais deviner une API tierce. Les points d'API pdf-lib et tesseract.js sont vérifiés dans la documentation avant d'écrire le code.

## Système de design

Neutres zinc, une seule couleur d'action : l'encre. Les pages portent la couleur, l'interface reste en retrait.

Variables : `--bg`, `--surface`, `--subtle`, `--line`, `--line-strong`, `--ink`, `--ink-2`, `--muted`, `--faint`, `--primary` (encre, inversée en sombre), `--on-primary`, `--danger`, `--ok`, `--canvas` et `--dot` pour la table de travail, `--paper-accent` (bleu) pour tout ce qui se pose sur le papier. Les anciens noms (`--panel`, `--well`, `--accent`, `--warn`…) restent des alias.

- Commandes autonomes en capsule ; commandes imbriquées (menu, palette d'outils) en arrondi concentrique au conteneur : 14 = 8 + 6, 14 = 9 + 5
- Action principale : fond encre, texte clair. Secondaire : fond blanc, filet. Discrète : sans fond, survol gris
- Icônes au trait, grille 24, classe `.i`, trait de 1,5 px à l'écran quelle que soit la taille (`vector-effect:non-scaling-stroke`), `currentColor`
- Bordure en pointillés : convention « provisoire, éditable » (zone de dépôt, poignées, emplacement de dépose)
- Accueil : la zone de dépôt seule, sans légende. Scène `.dropstage` : trois feuilles (`.dsx.a`, `.c`, `.b`) tombent, se posent en éventail sur l'emplacement pointillé `.dslot`, reçoivent surlignage (`.d-hl`), trait de stylo (`.d-pen`) et cadre de recadrage (`.d-crop`), se rassemblent puis s'effacent ; trois boucles de 8 s, toutes les animations de même durée et sans délai pour rester calées, puis repos : les rotations (`dsr*`) gardent leur fin effacée (`forwards`), le premier `animationend` pose `.rest` et l'éventail apparaît en fondu (`dsIn`). Une animation sans fin à côté du contenu distrait. Trajectoire courbe : x sur `.dsx`, y sur `.dsy`, rotation, échelle et opacité sur `.ds`. Transformations et opacité seulement. Les styles de repos sont l'éventail fixe, celui du mouvement réduit (règle globale). `.plate` rogne les feuilles qui arrivent d'au-dessus. `.shell.drag` efface les feuilles et ouvre l'emplacement. La zone `#intake` est un simple conteneur de dépôt, ni cliquable ni focalisable : le dépôt y est le geste premier (titre `.big`), et seul le bouton `#pick` (`label` du champ de fichier) ouvre le choix de fichier. Plat comme les autres boutons secondaires, son relief n'est fait que d'ombres (`--pick-lift` au survol, ombre intérieure à l'appui ; en sombre, où l'ombre se voit mal, la surface s'éclaircit aussi) : pas de dégradé, pas de couleur, l'essai multicolore façon boutons d'IA a été écarté car il dépareillait avec le design plat. Les images clés ont été calculées depuis une chronologie en secondes : garder les pourcentages cohérents entre eux
- Remplissage noir plein dans une icône : exclusif à la rédaction
- Vignettes : la page garde sa forme réelle, ombre portée par `drop-shadow` sur la case ; la sélection cerne la case, pas la page
- Éditeur d'annotation plein écran : en-tête, bande de propriétés, table de travail pointillée. La taille de la page se mesure sur la table (`clientWidth` moins les marges), jamais sur la fenêtre
- Copie de zone : l'état de `anClip`, et lui seul, décide. Vide = prélèvement (`clipsrc`), plein = pose (`clipdst`), quelle que soit la page ; la pose le vide. Rappeler l'outil ne le vide pas. `updateClipIcon` reflète l'état (classe `full`, miniature, infobulle), `clipCursor` dessine au canevas un curseur porteur (croix et miniature de la zone, image-set en double définition) posé par la variable `--clipcur` sur la scène, classes `tool-clip` et `clipfull` ; pose : un clic (`placeNatural`, taille d'origine en points, coin haut gauche à l'écran au point cliqué, `hit` forcé à -1 pour poser même sur un objet), un tracé (`placeFromDrag`) ; `clipRot` donne `rot` = `anDeg` moins `deg` de la copie, pour que le contenu garde l'orientation qu'il avait à l'écran ; `CLIP_HINT` rappelle les deux gestes ; `flyToClip` et `flyFromClip` animent l'envol dans les deux sens via `clipFly`, élément volant toujours dimensionné côté page pour que liseré et arrondi restent fins
- Pipette : `#anPick`, dernier bouton du nuancier `#anSwatches`, met `anPicking`. Le prélèvement se lit sur `anCanvas`, donc sur le document seul, sans les annotations, au centre de la loupe `#anLoupe` (onze pixels de la page agrandis sans lissage : c'est le pixel exact ; la loupe tourne avec la page). Souris : la loupe est le pointeur (`loupe-on` masque le curseur), un clic prélève. Doigt et stylet : la loupe se tient au-dessus du point, le geste ajuste, le relâcher prélève ; un second doigt (`pickTrack.multi`) rend le pincement et le déplacement de la vue sans rien prélever. La couleur prélevée devient la pastille `#anCustom` (`setCustom`, aussi posée par `markSwatch` quand un objet sélectionné porte une couleur hors nuancier) et passe par `applyColor`. Échap, un outil, une pastille terminent le prélèvement ; il survit au changement de page. Le gestionnaire de `anSvg` s'efface pendant le prélèvement, et la saisie de texte n'est pas validée par la perte de focus (`blur`).
- L'éditeur s'ouvre toujours sur l'outil Sélection (`setTool('select')` à l'ouverture), jamais sur le dernier outil : l'outil Image rouvrirait le choix de fichier
- Barre contextuelle : `syncBar()`, appelée par `renderAnnots` (et à la réouverture d'un texte), décide seule de la palette (`showSwatches`, séparateur `#anSwSep` compris), de l'épaisseur et des options de texte, d'après le texte en saisie, sinon l'objet sélectionné avec l'outil Sélection, sinon l'outil ; sélection à vide, image, zone copiée et recadrage d'objet n'affichent rien. `#anShapes` (formes, l'icône `#anShapeTool` porte la forme courante dans `data-tool`), `#anSizeWrap` regroupe les options de texte (police `anFont`, `anBold`, `anItalic`, taille), `#anWWrap` l'épaisseur. Texte : neuf polices (`FONTS`, ordre alphabétique). Helvetica, Times et Courier (`sans`, `serif`, `mono`) sont les polices standard du PDF (`FONT_STD`), non intégrées. Les six autres (`FONT_TWIN` : Aptos, Arial, Arial Narrow, Calibri, Times New Roman, Verdana) s'intègrent, réduites aux caractères employés (`embedFontOf`, une fois par document et par graisse), et le fichier intégré est celui qui s'affiche : la police du poste quand le navigateur la confie (`queryLocalFonts`, Chrome et Edge sur ordinateur, une seule demande par session faite pendant le geste qui choisit la police, `fontsOnDevice`, abandonnée au bout de 20 s ; une collection `ttcf` est écartée), sinon le jumeau (`twinUrl` : Arimo, Tinos, Carlito et Liberation Sans Narrow aux chasses de l'original ; DejaVu Sans et Source Sans 3 pour l'allure seule de Verdana et d'Aptos, faute de jumeau libre sur un CDN). `useFont(k,gras,italique)` charge la face (`FontFace` « Atelier k ») et renvoie la famille CSS (`FONT_CSS`) : tout dessin de texte, écran, vignette, mesure et saisie, passe par lui. Un échec reste acquis jusqu'au choix suivant de la police (`retryFont`), sinon chaque rendu relancerait la demande ; à l'export, une police manquante retombe sur Helvetica, avec un message. Liste `#anFontMenu` : enfant de la fenêtre, hors de la barre qui défile et la rognerait, placée sous le bouton `#anFontBtn`, feuille basse au téléphone ; chaque nom dans sa police, en gris le jumeau en usage sur l'appareil ; flèches haut et bas, Échap rend le focus là où il était. Une couleur choisie pendant la saisie vaut pour le texte en cours (`applyColor`, commun aux pastilles et à la pipette). Un appui sur une option, une couleur ou la pipette ne retire pas le focus de la saisie
- Appui sur un objet avec un outil de tracé : `hitIndex` à l'appui ; au relâcher, moins de 5 px de déplacement = `selectHit`, sinon tracé normal. Texte et image sans fichier en attente décident dès l'appui
- Insertion d'un PDF par l'outil image : `importPdfObject` enregistre la source (`addSource`), le sélecteur de pages passe en choix unique (`openAddPicker(..., pick)`, classe `over`), `preparePdfPending` rend un aperçu transparent (`background` de pdf.js) ; la pose crée une annotation `clip` sur la page entière, d'où export vectoriel, poignées et recadrage hérités
- Recadrage d'objet, non destructif : l'objet garde son original (`src`, et `box0` pour une zone copiée) et un cadre `cr` normalisé dans l'image. En édition, `anObjCrop={pg,i,full,n}` : `full` est le rectangle de l'image entière sur la page, `n` le cadre dans `full` ; `cropView` affiche l'objet entier. `cropToImage` et `imageToCrop` passent du repère affiché à celui de l'image selon `rot`. Dans le cadre, le glisser déplace l'image dessous (le cadre reste). Validation : `data` redécoupée depuis `src`, `box` recalculé depuis `box0`, rectangle posé sur le cadre. Changer d'outil, de page, sortir, double-cliquer ou appuyer hors du cadre valide ; Échap annule
- Éditeurs (`#annotModal`, `#cropModal`) : `user-select:none` et `selectstart` annulé hors champs, sinon Safari iPad sélectionne le texte de l'interface pendant un glisser
- Poignées dessinées petites (`.an-h`, sans événement) doublées d'une prise invisible (`.an-hit`, porteuse de `data-h`), traits en `non-scaling-stroke`
- Poignées : `handlesOf` choisit le jeu (extrémités `p0`/`p1` pour trait et flèche, quatre coins pour le texte, huit points ailleurs), `resizeAnnot` applique : coins proportionnels pour image et zone copiée, libres pour le reste, mise à l'échelle des points pour les tracés, du corps pour le texte
- Surligneur : nuancier fluo `#anFluo` distinct, couleur `anHlColor`, opacité `HL_OPACITY` et mode produit partout (SVG, vignette, `BlendMode.Multiply` de pdf-lib)
- Infobulles : un seul élément `#tip`, en position fixe, géré par délégation. Tout bouton sans texte visible affiche `data-tip`, sinon `aria-label`. Pas d'attribut `title` sur ces boutons, il doublerait l'infobulle. Le doigt n'en déclenche aucune
- Au téléphone : menus en feuille basse, palette d'outils en bas, au pouce
- Fenêtre de recadrage : sans recadrage existant, le cadre part de la page entière, jamais d'un retrait fixe (il coupait les documents à marges étroites) ni d'une détection d'office (le bouton n'aurait plus d'usage). Le serrage sur le contenu est le geste du bouton Supprimer les marges (`cropAuto`), marge conservée comprise. La scène `#cropStage` ne rogne pas : les poignées restent entières au bord de la page. Le voile est rogné à la page dans sa propre couche (`.cropdim`, fenêtre `#cropWin`, géométrie recopiée par `drawCropRect`), placée après le cadre, qui passe au-dessus par `z-index`
- Le recadrage s'ouvre aussi depuis l'éditeur (bouton `anCrop`, hors des outils à mode) : même fenêtre, passée au-dessus par la classe `over`. Échap ne ferme que le recadrage (`stopImmediatePropagation`), et l'éditeur recharge sa page à la fermeture
- Mode d'emploi : tableau `HELP` (sections, fiches `t`, `d`, mots-clés `k`, `tool` pour le bouton Utiliser), panneau `#anHelpPanel`. Recherche `helpSearch` : normalisation sans accents, mots vides retirés, mot exact 3, début de mot 2, même racine 1,5, faute de frappe (distance de Damerau-Levenshtein 1, ou 2 au-delà de six lettres) 1, titre compté double. Toute nouvelle fonction de l'éditeur ajoute sa fiche, avec ses synonymes, et `MODE-EMPLOI.md` se régénère depuis `HELP`
- Double appui : `isDoubleTap` le reconnaît dans le `pointerdown` de la scène (moins de 400 ms, moins de 10 px), `doubleTap` valide un recadrage d'objet ou ouvre un texte en modification. Pas d'évènement `dblclick` sur la scène : le premier appui redessine l'objet sous le pointeur, et le navigateur ne l'émet plus
- Une fonction, une seule façon de l'appeler. Minimiser les boutons
