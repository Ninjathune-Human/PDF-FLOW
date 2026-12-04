<p align="center">
  <img src="banner.svg" alt="Atelier PDF" width="100%">
</p>

# Atelier PDF

Outil de manipulation de PDF en un seul fichier HTML. Aucune installation, aucun compte, aucun serveur : tout le traitement se fait dans le navigateur, aucun fichier ni mot de passe ne transite par le réseau.

Application : https://ninjathune-human.github.io/PDF-FLOW/

## Fonctions

| Fonction | Détail |
|---|---|
| Organiser | Un clic sélectionne une seule page, la pastille ronde cumule la sélection. `Maj` + clic retient toutes les pages d'une page à l'autre, `Ctrl` + clic (`Cmd` sur Mac) en ajoute ou en retire une, où qu'elle soit. Recliquer une page retenue la laisse sélectionnée ; on relâche par la pastille, par une autre page ou par un clic dans le vide. Réorganisation par glisser-déposer. Suppression depuis la barre de sélection, immédiate et annulable. Déposer un PDF, une image ou un document Word sur le document ouvert ouvre le choix des pages à ajouter à la suite |
| Ajouter | Pages d'autres PDF ou images (JPEG, PNG, HEIC, WebP), prévisualisées avant insertion : on coche les pages voulues |
| Extraire | Sort la sélection courante dans un fichier séparé, sans altérer le document de travail |
| Déverrouiller | Retire un mot de passe connu ou des restrictions de permissions (qpdf-wasm). S'ouvre d'elle-même sur un PDF protégé |
| Rechercher | Plein texte dans la couche de texte du PDF et dans les mots reconnus par OCR. Sur la grille, les pages trouvées ressortent en jaune avec leur nombre d'occurrences et se sélectionnent, les autres s'estompent : le bouton Éditer n'ouvre alors qu'elles, et vider le champ rend la sélection d'avant ; dans l'éditeur, chaque occurrence est surlignée, Entrée passe de l'une à l'autre (Maj + Entrée pour revenir), et les flèches de page ne parcourent que les pages trouvées. Le bouton ✕ ou Échap vide le champ |
| Convertir | **Bêta.** Word en PDF : document .docx converti en pages PDF vectorielles, texte sélectionnable, puis choix des pages à insérer. PDF en Word : copie modifiable en .docx, paragraphes, polices, tailles, gras, alignements, tableaux Word avec filets, trames et cellules fusionnées, logos et images à leur place ; les pages numérisées passent par la reconnaissance et sont redressées si elles sont couchées |
| Recadrer | Rectangle ajustable, sur la page entière au départ, bouton Supprimer les marges pour serrer sur le contenu, page par page ou par lot, depuis le menu Modifier ou l'éditeur. Dans l'éditeur, avec une image ou une zone copiée sélectionnée, le bouton recadre l'objet seul, à la manière de Photoshop et d'Office, sans perte : l'original reste et peut être rendu |
| Pivoter | ±90°, par page ou par lot, depuis la barre de sélection |
| Supprimer les marges | Détection du contenu, marge conservée réglable, annulation à bascule |
| Éditer | Stylo, surligneur fluo (jaune, vert, magenta, bleu), formes (rectangle, ellipse, flèche, trait), texte avec police, taille, gras et italique, image ou page de PDF (vectorielle, choix de la page si le fichier en compte plusieurs). Un appui sélectionne un objet quel que soit l'outil ; ses poignées le déforment. Vectoriel à l'enregistrement |
| Polices du texte | Helvetica, Times et Courier, polices de base du PDF ; Aptos, Arial, Arial Narrow, Calibri, Times New Roman et Verdana, intégrées au fichier. Dans Chrome et Edge sur ordinateur, après accord, la police du poste est employée telle quelle ; ailleurs, une police libre la remplace, la même à l'écran et dans le PDF, nommée en gris dans la liste : Arimo, Liberation Sans Narrow, Carlito et Tinos, aux chasses de l'original, DejaVu Sans et Source Sans 3, d'allure voisine de Verdana et d'Aptos |
| Pipette | À côté des couleurs. Reprend une couleur de la page, loupe à l'appui (au doigt, au-dessus du doigt), pour le texte en cours de saisie, l'objet sélectionné ou le prochain tracé ; la couleur prélevée garde sa pastille dans le nuancier |
| Copier une zone | L'icône de l'outil sert de presse-papiers. Vide, le tracé copie la zone, qui file se loger dans l'icône ; pleine, le pointeur porte la miniature de la zone ; un clic la pose à sa taille, coin haut gauche au point cliqué, un tracé la pose dans le cadre, sur la même page ou une autre, puis l'icône se vide. Vectoriel, sans perte. Une fois posée, elle se déplace, se redimensionne et se recadre comme une image |
| Masque | Blanc par défaut, ou noir. Suppression réellement destructive : la zone est peinte au niveau du pixel avant réencodage. Le masque reste sur la couche la plus basse : un texte posé ensuite s'écrit dessus |
| OCR | Menu Convertir. Français, anglais ou les deux. Couche de texte invisible calée sur les mots détectés |
| Imprimer | Ouvre directement l'impression du système, avec les imprimantes installées et leurs pilotes ; le choix des pages s'y fait, avec les numéros de la grille. Pages imprimées telles qu'enregistrées : recadrages, annotations et masques compris. Sur iPad et iPhone, un message « Imprimer » confirme la première impression d'un document. `Ctrl` ou `Cmd` + `P` fait de même |
| Compresser | Trois préréglages, rastérisation et réencodage JPEG |
| Enregistrer | Vectoriel préservé, sauf sur les pages contenant un masque |
| Apparence | Mode clair par défaut, bascule vers le mode nuit, choix mémorisé. Respecte les réglages système de transparence réduite, de contraste renforcé et de mouvement réduit |

Le modèle est non destructif : recadrage, rotation, annotations, masques et OCR sont conservés en état et appliqués uniquement à l'enregistrement.

Une page recadrée s'affiche recadrée partout : vignette (rendue plus grande pour rester nette) et éditeur, limité à la zone conservée. Les annotations situées hors de cette zone restent stockées mais ne sont pas visibles dans l'éditeur.

L'orientation du document d'origine est respectée partout, vignettes comme éditeur. Un texte saisi sur une page pivotée s'écrit droit à l'écran et reste solidaire du papier si la page est pivotée ensuite.

## Usage

Ouvrir `atelier-pdf.html` dans un navigateur, ou passer par le lien ci-dessus, puis choisir ou déposer un PDF, une image ou un document Word : l'image et le document Word sont d'abord convertis en PDF. Conçu pour PC, iPad et iPhone, avec prise en charge du tactile et du stylet.

**Grille des pages.** La barre d'outils regroupe le menu Modifier (ajout, extraction, recadrage, marges, déverrouillage), le bouton Éditer, qui ouvre l'éditeur, le menu Convertir (reconnaissance de texte, Word en PDF, PDF en Word), un champ de recherche, puis Imprimer, Compresser et Enregistrer le PDF. Les rotations et la suppression vivent dans la barre de sélection, au-dessus des vignettes, puisqu'elles portent sur les pages choisies. Les pages se réordonnent au glisser, ou au clavier avec Alt + ← et → sur la sélection. Quitter l'onglet avec des modifications non enregistrées demande confirmation (sauf Safari d'iPad et d'iPhone, qui l'ignore). Au téléphone, les menus s'ouvrent en feuille basse.

**Éditeur.** Double-clic sur une vignette, ou bouton Éditer. Plein écran, en trois bandes : l'en-tête (pages, puis en icônes Annuler, Rétablir, Supprimer et mode d'emploi, puis Terminé), une barre de propriétés qui ne montre que ce dont l'outil ou l'objet sélectionné a besoin (couleurs, formes, options de texte, épaisseur), avec la recherche et le zoom, puis la table de travail avec sa palette d'outils : sélection, recadrage, stylo, surligneur, forme, texte, image, copie de zone, masque. Chaque outil affiche son nom au survol.

Le bouton ? de l'éditeur, ou la touche ?, ouvre un mode d'emploi interrogeable, tolérant aux fautes de frappe. Le même contenu est dans [`MODE-EMPLOI.md`](MODE-EMPLOI.md).

| Raccourci | Effet |
|---|---|
| ? | Ouvre le mode d'emploi de l'éditeur |
| Double-clic sur une vignette | Ouvre l'éditeur sur cette page |
| Maj + clic sur une vignette | Sélectionne de la dernière page cliquée à celle-ci, pages intermédiaires comprises |
| Ctrl + clic, Cmd + clic sur Mac | Ajoute une page à la sélection, ou l'en retire |
| Suppr, ou Retour arrière | Grille : supprime les pages sélectionnées, annulable. Éditeur : supprime l'objet sélectionné |
| Ctrl ou Cmd + Z | Éditeur : défait la dernière modification de la page (tracé, déplacement, taille, couleur, recadrage, suppression) |
| Ctrl ou Cmd + Maj + Z, Ctrl + Y | Éditeur : rétablit ce qui vient d'être défait |
| Échap | Ferme la fenêtre ouverte, vide le champ de recherche, annule le recadrage d'un objet ou la pipette |
| Entrée | Valide le texte saisi ou le recadrage d'un objet. Dans le champ Rechercher de l'éditeur : occurrence suivante, d'une page à l'autre |
| Maj + Entrée | Champ Rechercher de l'éditeur : occurrence précédente |
| ← →, Page précédente, Page suivante | Éditeur : change de page ; pendant une recherche, seulement parmi les pages trouvées |
| Appui simple sur un objet, quel que soit l'outil | Sélectionne l'objet ; un glisser trace |
| Appui hors de la page | Revient à l'outil de sélection |
| Glisser une zone vide, page agrandie | Déplace la vue, outil de sélection actif |
| Espace maintenu, bouton central, deux doigts | Déplace la vue |
| Ctrl ou Cmd + P | Imprime le document, aussi depuis l'éditeur |
| Ctrl ou Cmd + molette, pincement | Zoome |
| Maj + molette | Défilement latéral |

## Fichiers

| Fichier | Rôle |
|---|---|
| `atelier-pdf.html` | L'application entière : HTML, CSS et JS en ligne |
| `index.html` | Redirection, pour GitHub Pages |
| `sw.js` | Fonctionnement hors ligne depuis l'adresse publiée |
| `fonts/` | Liberation Sans Narrow, jumelle métrique d'Arial Narrow, absente des CDN. Fichiers d'origine, licence GPL v2 avec exception de police (`LICENCE-Liberation.txt`, `COPYING-GPL2.txt`) ; sources : [liberationfonts/liberation-sans-narrow](https://github.com/liberationfonts/liberation-sans-narrow) |
| `manifest.json`, `icons/` | Installation comme application : barre d'adresse de Chrome ou Edge sur PC, Partager › « Sur l'écran d'accueil » sur iPad et iPhone |
| `docx-labo.html` | Laboratoire de la conversion Word : mesure la fidélité d'une conversion |
| `MODE-EMPLOI.md` | Mode d'emploi de l'éditeur |
| `CHANGELOG.md` | Historique des versions |
| `.github/workflows/tag-deploye.yml` | Après chaque déploiement réussi, place le tag `deploye` sur le commit publié |
| `CLAUDE.md` | Conventions d'architecture et de design, à lire avant toute modification |

## Dépendances

Chargées par CDN à l'exécution, pas de build :

- [pdf-lib](https://pdf-lib.js.org/) 1.17.1, mutation des pages et dessin vectoriel
- [pdf.js](https://mozilla.github.io/pdf.js/) 3.11.174, rendu des pages en canvas
- [qpdf-wasm](https://github.com/neslinesli93/qpdf-wasm) 0.3.1, déverrouillage, chargé à la demande
- [tesseract.js](https://tesseract.projectnaptha.com/) 5, OCR, chargé au premier usage
- [docx-preview](https://github.com/VolodymyrBaydalka/docxjs) 0.4.1 et [JSZip](https://stuk.github.io/jszip/) 3.10.1, lecture et composition des fichiers Word, chargés au premier usage
- [@pdf-lib/fontkit](https://github.com/Hopding/fontkit) 1.1.1, intégration des polices dans le PDF converti et dans le texte de l'éditeur, chargé au premier usage
- Polices [Arimo, Tinos et Carlito](https://fontsource.org/), licence OFL, jumelles métriques d'Arial, Times New Roman et Calibri ; [DejaVu Sans et Source Sans 3](https://fontsource.org/), licence OFL, d'allure voisine de Verdana et d'Aptos ; chargées au premier usage
- Police d'interface [Geist et Geist Mono](https://vercel.com/font), licence OFL, via @fontsource-variable 5.3.0

Une connexion est donc nécessaire au premier chargement. Ensuite, depuis l'adresse publiée, l'outil fonctionne hors ligne : `sw.js` garde l'application, pdf-lib, pdf.js et les polices dès la première visite, et chaque module chargé à la demande (reconnaissance de texte, déverrouillage, conversion Word) après sa première utilisation. Le pied de page l'indique : « L'outil fonctionne hors ligne, seules les bibliothèques d'outils sont téléchargées au chargement de l'application ».

## Limites connues

- Le déverrouillage suppose un mot de passe connu. Aucune tentative par force brute n'est possible ni prévue.
- La compression transforme le texte natif en image : il n'est plus sélectionnable dans le fichier compressé.
- La fenêtre de recadrage de page affiche la page non tournée, contrairement à la grille et à l'éditeur.
- La conversion Word est en bêta. Fidèle sur les documents courants, courrier, compte rendu, CV. Approchée sur les zones de texte, formes, trames à motif et champs calculés. La pagination suit celle de Word lorsque le fichier en garde la trace, c'est-à-dire lorsqu'il a été enregistré en dernier par Word ; sinon elle est recalculée. Pour un rendu exact, exporter en PDF depuis Word ou Pages. `docx-labo.html` mesure la fidélité d'une conversion sur un fichier donné.
- La recherche positionne le surlignage au prorata des caractères : sur une police à chasse variable, il peut déborder d'un caractère. Les textes pivotés à l'intérieur du PDF, cartouches verticaux notamment, sont mal encadrés.
- Les vignettes sont calculées à l'approche de l'écran, avec un écran d'avance : un défilement très rapide sur un long document peut laisser voir un instant des pages grises.
- Hors ligne seulement depuis l'adresse publiée : un fichier ouvert depuis le disque n'y a pas droit, le navigateur le refuse. Sur iPad et iPhone, Safari efface les données d'un site non visité depuis sept jours ; ajouter l'outil à l'écran d'accueil les préserve.
- Les fonctions qui déclenchent un téléchargement ne fonctionnent pas dans un aperçu en bac à sable : ouvrir le fichier directement dans le navigateur.
- Verdana et Aptos n'ont pas de jumelle libre aux mêmes chasses : hors de Chrome et Edge sur ordinateur, DejaVu Sans et Source Sans 3 les remplacent, d'allure voisine, et un texte y occupe une largeur un peu différente. Arial Narrow ne se charge pas depuis un fichier ouvert sur le disque.

## Licence

À définir.
