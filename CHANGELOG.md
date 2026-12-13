# Journal des évolutions

## 13 décembre 2026

### Recadrage

- La fenêtre de recadrage montre la page dans son orientation réelle, qu'elle ait été pivotée dans l'atelier ou qu'elle arrive déjà tournée dans le fichier : la zone tracée est celle qu'on retrouve dans la vignette et dans l'éditeur.
- Appliqué à toutes les pages, le recadrage garde la même zone à l'écran sur chacune, quelle que soit son orientation.

### Icônes

- Toutes les icônes passent à Phosphor (Regular), un seul dessin cohérent dans les menus, les barres et l'éditeur ; seule la marque garde son trait.
- L'outil actif de l'éditeur prend la couleur de son outil, dessin plus épais en blanc, avec un petit rebond à la sélection : le bleu pour Sélectionner, le violet pour le Stylo, le jaune pour le Surligneur, et ainsi de suite. Les autres restent sobres, et s'inclinent légèrement au survol de la souris.
- Le README cite Phosphor Icons (MIT) parmi les composants.

### iPad et iPhone

- Plus de zoom de la page à la saisie : champs de recherche, mot de passe, tailles et texte posé sur la page s'écrivent à 16 px au moins, en dessous desquels Safari agrandit la page sans la rétablir.
- Plus de « tirer pour actualiser » : le geste rechargeait la page et effaçait le travail en cours.
- Les survols ne restent plus collés au doigt (vignette soulevée, pastille grossie), plus de flash bleu à l'appui, et un appui long sur un menu ne sélectionne plus son libellé.
- Les commandes répondent dès que le doigt se pose : léger enfoncement des boutons, outils et pastilles.
- Pastilles, pipette, effacement de la recherche et flèches de page ont une zone d'appui de 44 px, sans changer leur dessin.
- Texte non grossi en paysage sur iPhone.

### Éditeur

- La recherche et le zoom gardent leur place quel que soit l'outil. Au téléphone, la barre passe sur deux rangs : les options de l'outil, puis recherche et zoom ; la page ne saute plus quand on change d'outil.
- Déplacée au doigt, la vue garde son élan au relâcher, résiste aux bords puis revient se caler.

### Pages

- Glisser une page reste fluide sur les longs documents, un second doigt posé en route est ignoré, et l'emplacement suit pendant le défilement automatique même si le doigt ne bouge plus.
- À l'ouverture, la zone de dépôt affiche « Ouverture… », puis l'espace de travail apparaît avec toutes ses pages : le pied de page ne saute plus.
- Le message « Annuler » ne s'efface plus sous le pointeur ni dans un onglet caché.
- Enregistrer et Imprimer gardent leur largeur pendant le travail : les boutons voisins ne bougent plus. Imprimer montre l'avancement en pages.

### Démarrage et confort

- Le mode sombre s'ouvre directement en sombre, sans éclair clair.
- La page s'affiche sans attendre le chargement de pdf-lib et pdf.js, et la police Geist est demandée dès le début.
- Une fenêtre ouverte bloque le défilement de la page derrière elle.
- Mouvement réduit : les fondus restent, seuls les déplacements, rebonds et zooms animés disparaissent.

## 4 décembre 2026

### Éditeur

- Pipette, à côté des couleurs : elle reprend une couleur de la page pour le texte en cours de saisie, l'objet sélectionné ou le prochain tracé. Une loupe montre le point visé et sa valeur ; au doigt, elle se tient au-dessus du doigt, et le relâcher prélève. La couleur prélevée garde sa pastille dans le nuancier. Échap annule.
- Six polices de plus pour le texte : Aptos, Arial, Arial Narrow, Calibri, Times New Roman et Verdana, choisies dans une liste où chaque nom s'écrit dans sa police. Elles sont intégrées au PDF, et le fichier intégré est celui qui s'affiche : la police du poste dans Chrome et Edge sur ordinateur, après accord ; ailleurs une police libre, nommée en gris dans la liste.
- Une couleur choisie pendant la saisie d'un texte s'applique à ce texte, au lieu de valider la saisie.
- Helvetica s'affiche en Helvetica sur Mac, iPad et iPhone, et non plus dans la police du système.

## 30 novembre 2026

### Installation et hors ligne

- L'outil s'installe comme une application : sur PC depuis la barre d'adresse de Chrome ou Edge, sur iPad et iPhone par Partager › « Sur l'écran d'accueil ». Manifeste, icônes (carré d'encre et feuille au trait, la marque de la bannière) et couleur de barre, qui suit le mode clair ou sombre.
- Le cache hors ligne s'appelle désormais `atelier-pdf::v3` et ne supprime que ses propres anciennes versions : les autres apps publiées sur la même adresse gardent les leurs. L'ancien cache `atelier-pdf-v2` est retiré à la mise à jour.
- qpdf-wasm (déverrouillage) est figé en version 0.3.1 : une nouvelle version publiée ne peut plus se mêler à l'ancienne gardée hors ligne. Les scripts du CDN sont chargés en mode CORS, ce qui évite à Chrome de compter chacun environ 7 Mo dans le quota de stockage, et le service worker ne garde que ce qui vient de `cdn.jsdelivr.net`.

### Interface

- Quitter l'onglet avec des modifications non enregistrées demande confirmation (PC ; Safari d'iPad et d'iPhone ignore cette demande).
- Les pages se déplacent au clavier : Alt + ← ou → sur la sélection, ou sur la page qui a le focus. Chaque vignette est annoncée « Page n » aux lecteurs d'écran.
- L'animation d'accueil s'arrête après trois boucles et pose l'éventail en fondu.
- Typographie française dans toute l'interface : espaces insécables avant « : ; ! ? % » et dans les guillemets, tailles de fichier écrites « 1,5 Mo ».
- Divers : textes indicatifs terminés par « … », zone de saisie du texte d'annotation et bouton de zoom nommés, plus d'infobulle système en double sur Ajouter des pages et Supprimer les marges, anneau de focus du curseur visible sous Firefox, barre de progression animée sans recalcul de mise en page, pas de délai au double appui sur les commandes, défilement des fenêtres qui ne déborde plus sur la page.

## 27 novembre 2026

### PDF en Word (bêta)

- Nouveau : Convertir › PDF en Word. Les pages sélectionnées, ou tout le document, deviennent un document Word modifiable, une section par page au même format.
- PDF natif : texte, polices et tailles d'origine (les clones métriques Liberation, Arimo, Tinos, Carlito sont rendus à leurs équivalents Arial, Times New Roman, Calibri), gras et italique tirés du nom de police.
- Page numérisée : reconnaissance du texte en deux passages (mise en page, puis texte épars pour les mots isolés), corps déduit de la hauteur des mots, gras décidé par ligne d'après l'épaisseur des traits, couleur lue sur les pixels ; une page couchée est redressée. Le texte reconnu est en Arial.
- Mise en page recomposée : paragraphes, alignements (gauche, centré, droite, justifié), retraits et alinéas, interlignes et espacements mesurés ; les colonnes d'une même ligne deviennent des tabulations, alignées à droite quand les montants le sont ; un bloc posé à côté d'un autre (logo et cartouche) devient une zone de texte à sa place.
- Logos, filets, aplats et photos sont découpés du rendu, texte effacé, et posés à leur position ; le papier d'un dessin au trait devient transparent.
- Tableaux : un tableau tracé (filets, bandeaux de couleur) devient un vrai tableau Word. Colonnes prises sur les filets verticaux, ou sur les alignements du texte quand il n'y en a pas ; une rangée par filet, ou par ligne de texte dans un tableau ouvert, la suite d'une cellule qui passe à la ligne restant dans sa cellule ; bordures à leur épaisseur et leur couleur, trames, cellules fusionnées en largeur et en hauteur (en-tête sur deux niveaux), alignement de chaque colonne (montants à droite, unités centrées). Les lignes de totaux posées au-dessus d'un bandeau le rejoignent.
- Tableau numérisé : les filets sont effacés et les bandeaux éclaircis avant la lecture, un filet n'est donc plus lu comme un I ou un crochet ; chaque bandeau est relu seul. Le corps des mots est mesuré au demi-contraste de l'encre, que le flou de la numérisation n'épaissit pas, et les tailles voisines d'une page se rejoignent : le texte d'un tableau garde un corps régulier.
- Un mot oublié par la lecture (lettre isolée d'un titre) est relu seul. Un filet ou un aplat issu d'une photo, la barre d'une grande lettre grasse ou le liseré entre deux cellules d'un même bandeau ne sont pas pris pour des éléments de tableau.

### Reconnaissance de texte

- Corrigé : la reconnaissance échouait aussitôt avec « createWorker is not a function ». Le module de tesseract.js 5 ne livre qu'un export par défaut, et c'est lui qui porte `createWorker`.
- Version du moteur figée (5.1.1) au lieu de « la dernière 5.x » ; cache hors ligne renouvelé en conséquence.
- Après un échec de téléchargement (connexion coupée), un nouvel essai retente vraiment le chargement au lieu de répéter l'échec mémorisé par le navigateur, et l'ancien message d'erreur s'efface au lancement.

## 25 novembre 2026

### Pied de page

- Nouvelle mention : « L'outil fonctionne hors ligne, le traitement est effectué entièrement dans le navigateur. Aucun fichier ni mot de passe ne transite par le réseau. » Là où le hors ligne n'est pas disponible (fichier ouvert depuis le disque, aperçu intégré), la phrase commence à « Le traitement est effectué ».
- La mention est centrée, comme le titre, l'accroche et la zone de dépôt.

### Accueil

- Le dépôt passe au premier plan : « Déposez un fichier » devient le titre de la zone, sous la scène animée, avec « PDF, image ou document Word » en dessous. Le choix d'un fichier devient l'issue secondaire, en petit bouton à filet « ou choisir un fichier ».
- Seul ce bouton réagit au survol et au clic : la zone de dépôt n'est plus cliquable, elle n'est pas un bouton. Plat comme le reste de l'interface, son relief tient à ses ombres : posé au repos, il se soulève au survol et s'enfonce à l'appui.
- La bande des six fonctions numérotées sous la zone de dépôt disparaît : le titre et la phrase d'accroche disent déjà tout.
- Zone de dépôt animée : trois feuilles, un PDF, une image et un document Word, tombent dans la zone et se posent en éventail sur un emplacement pointillé. Un surlignage s'y trace, un trait de stylo entoure une ligne, un cadre de recadrage se resserre sur l'image, puis les feuilles se rassemblent en une pile qui s'allège et s'efface. Boucle de 8 secondes. Quand un fichier est tenu au-dessus de la zone, les feuilles s'effacent et l'emplacement s'ouvre. Avec le mouvement réduit du système, l'éventail reste fixe.
- La zone de dépôt a la même marge en haut que sur les côtés et en bas : sa marge du haut s'échappait du panneau, qui la repoussait vers l'extérieur.

### Fichier

- « Nouveau fichier » devient « Retour accueil » et passe dans la barre du haut, à côté du mode nuit, à la même hauteur que lui. Il n'apparaît qu'avec un document ouvert : à l'accueil, il n'y a nulle part où revenir.

### Recadrage

- Sur une page jamais recadrée, le cadre part de la page entière. Le cadre fixe en retrait de 4 % qu'elle proposait coupait les documents à marges étroites (logo, bandeaux de tableau, montants en bord de page).
- « Détecter le contenu » devient « Supprimer les marges », comme dans le menu Modifier : le bouton serre le cadre sur le contenu, marge conservée comprise.
- Les poignées du cadre restent entières quand il touche le bord de la page : elles débordent sur la table au lieu d'être coupées à moitié. Le voile hors du cadre reste limité à la page.

### Éditeur

- La barre de propriétés ne montre plus que ce dont l'outil a besoin. Sélection sans objet choisi, recadrage, image et copie de zone : ni couleurs ni épaisseur. Un objet sélectionné fait paraître ses propres réglages (couleur, épaisseur, options de texte), qui disparaissent quand on le relâche ; une image ou une zone copiée n'en a pas.
- L'éditeur s'ouvre toujours sur la flèche de sélection, au lieu du dernier outil utilisé : rien ne se trace au premier appui, et sortir avec l'outil Image ne redemande plus un fichier à l'entrée suivante.

## 24 novembre 2026

### Impression

- Nouveau bouton Imprimer, à côté de Compresser (icône au téléphone) : il ouvre directement l'impression du système, avec les imprimantes installées et leurs pilotes. Le choix des pages se fait dans cette boîte, avec les numéros de la grille. Les pages sortent telles qu'enregistrées, recadrages, annotations et masques compris.
- Les pages préparées restent prêtes tant que le document ne change pas : une nouvelle impression s'ouvre aussitôt. Sur iPad et iPhone, Safari n'ouvrant l'impression que pendant un geste, un message « Imprimer » confirme après la première préparation.
- `Ctrl` ou `Cmd` + `P` imprime le document, aussi depuis l'éditeur, au lieu de l'interface.

### Convertir

- « Document Word… » devient « Word en PDF… » : le menu dit le sens de la conversion.

### Éditeur

- Copier une zone : tant que la zone copiée attend d'être posée, la croix du pointeur porte sa miniature, comme les curseurs dynamiques d'ArchiCAD.
- Un simple clic pose la zone copiée à sa taille d'origine, son coin haut gauche au point cliqué, même sur un objet déjà posé ; le tracé d'un cadre reste possible. Un message rappelle les deux gestes après la copie et quand on rappelle l'outil.
- Une zone copiée sur une page tournée se pose dans l'orientation qu'elle avait à l'écran. Elle apparaissait jusqu'ici couchée d'un quart de tour.

### Grille

- Sélection comme dans un explorateur de fichiers : `Maj` + clic retient toutes les pages depuis la dernière cliquée, pages intermédiaires comprises ; `Ctrl` + clic (`Cmd` sur Mac) ajoute ou retire une page, où qu'elle soit.
- Plus de double cadre sur la page cliquée avec `Maj` ou `Ctrl` : le cadre de focus ne s'affiche qu'en navigation au clavier.
- Un clic sur une page déjà sélectionnée ne la relâche plus : le double-clic pour l'éditer se fait sans clignotement de la pastille. On relâche par la pastille, par une autre page ou par un clic dans le vide de la zone des pages.

### Pied de page

- Nouvelle mention : « L'outil fonctionne hors ligne, seules les bibliothèques d'outils sont téléchargées au chargement de l'application. » Là où le hors ligne n'est pas disponible (fichier ouvert depuis le disque, aperçu intégré), seule la seconde moitié s'affiche.
- « Exporter le PDF » devient « Enregistrer le PDF », « Enregistrer » au téléphone pour laisser sa place au champ de recherche. Les messages suivent : « Enregistrement… », « L'enregistrement a échoué ». Sur grand écran, le double espace apparu avant « le PDF » disparaît.

### Dépôt

- Après chaque déploiement GitHub Pages réussi, le tag `deploye` se place sur le commit publié (`.github/workflows/tag-deploye.yml`).

## 9 novembre 2026

### Hors ligne

- Plus d'avertissement en console quand un navigateur refuse le service worker (aperçu intégré à une application iOS, navigation privée) : c'est attendu, l'outil fonctionne alors en ligne, sans la mention hors ligne.
- Depuis l'adresse publiée, l'outil fonctionne sans connexion après la première visite : nouveau fichier `sw.js`, qui garde l'application, pdf-lib, pdf.js et les polices, puis chaque module chargé à la demande (OCR, déverrouillage, Word) après son premier usage. Le pied de page l'indique. Mises à jour reçues dès qu'on est de nouveau en ligne.

### Grille

- Les vignettes se calculent au fil du défilement, un écran d'avance, au lieu de toutes à l'ouverture : un long document s'affiche aussitôt. Une vignette pas encore affichée n'est pas recalculée à la sortie de l'éditeur, elle le sera à jour en arrivant à l'écran.

### Éditeur

- Outil Texte : la saisie s'ouvre, clavier compris, dès le premier appui sur la page. Sur iPad et iPhone, il fallait toucher deux fois : le focus, donné après un court délai, n'était plus tenu pour un geste et Safari n'ouvrait pas le clavier.
- Le masque, blanc ou noir, reste toujours sur la couche la plus basse, dans l'éditeur, la vignette et l'export : un texte ou un tracé posé dessus reste visible. L'outil Texte écrit sur un masque au lieu de le sélectionner.
- Le double-clic sur un texte pour le modifier, et sur un objet en cours de recadrage pour valider, fonctionne de nouveau, à la souris comme au doigt et au Pencil : il est reconnu sur les appuis eux-mêmes, le premier clic redessinant l'objet et privant le navigateur de son double-clic.
- Changement de page au clavier : ← →, Page précédente, Page suivante, en suivant le filtre de recherche comme les flèches de l'en-tête.
- Dans le champ Rechercher de l'éditeur, Entrée mène à l'occurrence suivante, Maj + Entrée à la précédente, en changeant de page si besoin et en bouclant au bout. L'occurrence courante ressort en orangé, le compteur indique sa position, et la vue agrandie se recentre sur elle. Le cadre des occurrences garde la même finesse à tous les zooms.
- Les touches tapées dans un champ de l'éditeur (taille du texte notamment) n'agissent plus sur la page : Retour arrière dans Taille supprimait l'objet sélectionné.
- Historique complet, page par page : Annuler défait la dernière modification, quelle qu'elle soit (tracé, déplacement, poignées, couleur, épaisseur, texte, recadrage d'objet, suppression), et Rétablir la refait (flèche voisine, Ctrl ou Cmd + Maj + Z, Ctrl + Y). Avant, Annuler retirait seulement le dernier objet posé : après une suppression, il effaçait un autre objet au lieu de rendre le supprimé.
- Pendant un recadrage d'objet, Annuler abandonne le recadrage.
- En-tête allégé : Annuler, Rétablir et Supprimer en icônes seules, avec infobulle, suivies du mode d'emploi, juste avant Terminé.

### Barre d'outils

- L'accueil ouvre aussi une image ou un document Word, converti en PDF. Plusieurs fichiers déposés : le premier ouvre la session, les autres passent par le choix des pages.
- Un document Word ou une image déposés sur le document ouvert s'y ajoutent, par le même choix des pages. Le Word n'exige plus de passer par Convertir.

- La suppression de pages n'est plus confirmée : elle s'exécute aussitôt et le message propose Annuler, comme le veut la règle « annuler plutôt que confirmer ».
- Échap ferme la fenêtre Reconnaissance de texte, sauf pendant l'analyse.
- Après un déverrouillage, « Éditer ce PDF » devient « Ouvrir ce PDF », « Éditer » désignant désormais l'éditeur.
- Accueil et bannière : « 02 Annoter » devient « 02 Éditer ». Dans l'éditeur, le champ de recherche s'élargit pour que le compteur ne soit plus coupé.

- Le menu Éditer devient Modifier. Annoter devient Éditer, un bouton direct qui ouvre l'éditeur : son seul autre article, la reconnaissance de texte, passe dans Convertir, avant Document Word.

### Dépôt

- Bannière redessinée sur la nouvelle identité : neutres zinc, table de travail pointillée, cadre de rognage. Texte en Geist vectorisé, rendu identique sans police installée.
- README revu de bout en bout : description de l'éditeur, raccourcis complets, liste des fichiers du dépôt.

### Recherche

- Le filtre sélectionne les pages trouvées, qui gardent leur jaune : il suffit de taper le mot puis d'appuyer sur Éditer pour n'ouvrir qu'elles. Vider le champ rend la sélection d'avant.
- Dans l'éditeur, pendant une recherche, les flèches de page ne parcourent que les pages qui contiennent le mot ; le sélecteur passe au jaune et compte les pages trouvées.
- Les pages qui contiennent le mot cherché ressortent sur la grille : fond jaune, liseré, pastille du nombre d'occurrences ; les autres s'estompent. Surlignage plus franc sur les vignettes.
- Croix ✕ dans les champs de recherche, grille et éditeur : vide la recherche, retire les marques et rend la main au clavier.
- Dans l'éditeur, chaque occurrence est surlignée en jaune cerné d'orange, et s'annonce d'un rebond à l'ouverture de la page.

### Mode d'emploi

- **Mode d'emploi intégré à l'éditeur** : bouton ? en haut ou touche ?, panneau latéral qui laisse la page visible. Une fiche courte par geste, rangée en quatre parties : naviguer, dessiner et écrire, modifier un objet, chercher et terminer. Bouton « Utiliser » pour activer directement l'outil décrit.
- **Interroger les fonctions** : champ « Que voulez-vous faire ? », recherche tolérante (mots dans n'importe quel ordre, accents et mots vides ignorés, fautes de frappe et débuts de mot acceptés, synonymes du métier comme caviarder ou rogner). Résultats classés, « Résultats approchants » à défaut ; ✕ efface, Échap vide puis ferme, Entrée ne garde que la meilleure fiche.
- `MODE-EMPLOI.md` : le même contenu, en document.

### Refonte graphique

- Police Geist sur tous les appareils, Geist Mono pour les numéros de page et les étiquettes. Fini le repli sur Segoe UI sous Windows.
- Neutres zinc, action principale en encre, une seule couleur bleue réservée à ce qui se pose sur le papier.
- Boutons proportionnés au texte : 14 px dans 36 px au pointeur, 44 px au doigt. Capsules pour les commandes autonomes, arrondis concentriques dans les menus et la palette.
- Jeu d'icônes redessiné sur une grille unique, trait constant de 1,5 px.
- Page d'accueil : titre « Atelier PDF », une phrase, zone de dépôt en pointillés, légende numérotée des fonctions sur une trame de dessin.
- Largeur iPad portrait : menus sur un rang, recherche, Compresser et Exporter sur le second ; plus de bouton renvoyé seul à la ligne.
- Vignettes à la forme réelle de la page, paysage compris ; numérotation 01, 02… ; pastille de cumul discrète au repos.
- Éditeur d'annotation plein écran : en-tête avec navigation de page, bande de propriétés, palette d'outils groupée avec info-bulles, table de travail pointillée. La page se dimensionne sur la place réellement disponible.
- Au téléphone : menus en feuille basse, Compresser en icône, palette d'outils au pouce.

### Nouveautés

- Menus Modifier et Ajuster fusionnés en un menu **Éditer** : ajout, page blanche, extraction, puis recadrage et marges, puis déverrouillage.
- **Recadrer depuis l'éditeur d'annotation** : bouton dans la palette, même fenêtre de recadrage, la page se recharge recadrée.
- **Surligneur fluo** : quatre teintes propres, jaune, vert, magenta, bleu, mémorisées à part des couleurs d'encre. Encre en mode produit, opacité 0,6, à l'écran, sur les vignettes et à l'export : le texte dessous reste noir. Nouvelle icône de marqueur à nez biseauté.
- **Barre contextuelle** : une seule icône « Formes » dans la palette ; la barre propose rectangle, ellipse, flèche et trait, l'icône garde la dernière forme choisie. L'outil Texte y affiche police (sans empattement, avec empattements, chasse fixe), taille, gras et italique, applicables à la saisie en cours ou au texte sélectionné ; l'export utilise les polices standard du PDF correspondantes. L'épaisseur n'apparaît que pour les tracés et les formes.
- **Appui simple sur un objet = sélection**, quel que soit l'outil : l'éditeur passe en sélection, poignées visibles. Un glisser continue de tracer, même s'il part d'un objet existant.
- **Masque noir ou blanc** : l'outil de rédaction, renommé Masque, propose ses deux teintes dans la barre des couleurs, blanc par défaut. Le masque blanc reste repéré par un liseré pointillé dans l'éditeur ; à l'export, l'un comme l'autre efface réellement le contenu. L'outil « Corriger le texte » (masque blanc et texte) est supprimé : un masque blanc puis l'outil Texte font la même chose.
- **Insérer un PDF comme objet** : l'outil d'insertion d'image accepte aussi les PDF. Une page, elle est prête à poser ; plusieurs, une fenêtre propose de choisir laquelle. La page posée reste vectorielle à l'export, sans fond ajouté, et se déplace, se redimensionne et se recadre comme une zone copiée.
- **Recadrer un objet**, selon les usages de Photoshop et d'Office : dans l'éditeur, une image ou une zone copiée sélectionnée se recadre par le bouton Recadrer. Équerres aux coins et barrettes aux côtés, partie masquée voilée, tiers affichés pendant le réglage, image glissable sous le cadre. Entrée, double-clic, Valider ou appui hors du cadre pour appliquer, Échap pour annuler. Non destructif : rouvrir le recadrage montre l'image entière et permet de rendre ce qui avait été retiré. Une zone copiée reste vectorielle à l'export. Sans sélection, le bouton recadre la page.
- **Copie de zone, icône dynamique** : l'icône est un réceptacle. Vide, cadre pointillé, le tracé copie ; la zone copiée s'envole vers l'icône et s'y affiche en miniature. Pleine, le tracé colle, sur la même page ou une autre : la zone sort de l'icône et vient prendre place dans le cadre tracé, l'icône se vide et redevient disponible. Auparavant l'outil reposait toujours la première zone copiée.
- **Poignées affinées** : disque blanc de 8 px cerclé de bleu, posé sur un cadre de sélection continu d'un pixel, à l'écran comme au zoom. La zone de prise, invisible, reste large au doigt et au Pencil. Même traitement dans la fenêtre de recadrage de page.
- **Poignées de forme sur tout objet sélectionné** : huit poignées pour rectangles, ellipses, masquages, rédactions, tracés, images et zones copiées ; deux extrémités pour les flèches ; quatre coins pour un texte, qui en changent la taille.
- **Infobulles** sur tous les boutons à icône, dans l'application comme dans l'éditeur : souris, trackpad, survol du Pencil, focus clavier. Jamais rognées par leur conteneur.
- Éditeur : un appui sur la table, hors de la page, rend l'outil de sélection. L'outil « Déplacer la vue » disparaît : la sélection déplace les éléments, et la vue se déplace en glissant une zone vide quand la page est agrandie, à deux doigts, à la molette, ou espace maintenu.
- Dépôt d'un PDF sur le document ouvert : choix des pages, ajout à la suite.
- Copie d'une zone vers une autre page, vectorielle, redimensionnable par les coins (proportions gardées) ou par les côtés.
- Sélection exclusive au clic, cumul par la pastille ronde, suppression confirmée puis annulable. Plus de bouton de suppression sur chaque vignette.
- Une page recadrée s'ouvre recadrée dans l'éditeur ; vignettes et zones copiées rendues plus nettes.

### Corrections

- iPad : glisser dans l'éditeur, au doigt ou au Pencil, déclenchait une sélection de texte qui surlignait « 100 % » et une partie de l'écran. Plus aucun texte d'interface ne se sélectionne dans les éditeurs ; les champs restent éditables.
- Désélectionner, Supprimer les pages et le champ Taille restaient visibles malgré l'attribut `hidden` : la règle `[hidden]` est désormais prioritaire partout.

## 22 septembre 2026

### Nouveautés

- **Conversion de documents Word, en bêta.** Nouveau menu Convertir. Un .docx est composé sur l'appareil avec des polices à métrique identique à celles de Word, coupé aux endroits où Word a coupé les pages, puis réécrit en PDF vectoriel au texte sélectionnable et interrogeable. Les pages converties passent par la fenêtre de choix avant insertion, avec un avertissement listant les éléments approchés.
- **Laboratoire de conversion**, `docx-labo.html` : page autonome qui mesure la fidélité d'une conversion, nombre de pages, débordement, écart de largeur, polices substituées.

### Interface

- Menu « Pages » renommé « Modifier ». Ajouter, insérer et extraire forment une section, Déverrouiller une autre.

### Corrections

- La zone de messages restait affichée vide en permanence : une règle d'affichage neutralisait l'attribut `hidden`.

## 21 septembre 2026

### Nouveautés

- **Recherche plein texte.** Champ dans la barre d'outils et dans l'éditeur d'annotation, synchronisés. Interroge la couche de texte et les mots OCR, surligne en jaune sur les vignettes et dans l'éditeur, sans rien écrire dans le document. Signale quand un document n'a aucun texte et suggère l'OCR.
- **Images dans l'éditeur d'annotation.** Nouvel outil : choix du fichier, tracé de l'emplacement, rapport d'origine conservé, retour automatique à la sélection après la pose.
- **Ajout de pages prévisualisé.** Les fichiers choisis s'affichent en vignettes, on coche les pages à insérer.
- **Suppression au clavier**, Suppr ou Retour arrière, et **annulation** de toute suppression.

### Interface

- Barre d'outils : Pages, Ajuster, Annoter, Rechercher, puis Compresser et Exporter. Le sélecteur Éditer / Déverrouiller disparaît : Déverrouiller devient une commande du menu Pages, en fenêtre.
- Rotations déplacées dans la barre de sélection, icônes redessinées avec une pointe tangente à l'arc.
- Extraction déplacée dans le menu Pages.
- « Effacer » renommé « Désélectionner », menu « Contenu » renommé « Annoter ».
- Barre de l'éditeur d'annotation normalisée : une hauteur, une taille de texte, deux graisses.

### Conformité aux HIG d'Apple

- Préférences système de transparence réduite et de contraste renforcé prises en compte.
- Plus aucune boîte de dialogue système : messages discrets, non bloquants, annoncés aux lecteurs d'écran, proposant toujours une issue.
- Tenue de la mise en page à taille de texte doublée.
- Échelle typographique ramenée à cinq crans, plancher à 11 px.
- Propriétés CSS logiques uniquement.
- Mention exacte du téléchargement des bibliothèques au premier chargement.

### Corrections

- Le déverrouillage d'un PDF protégé à l'ouverture ne pouvait pas aboutir : les octets du document sont désormais conservés.
- L'import d'image échouait sur une page ouverte depuis le disque, par teintage du canevas.
- Le double-clic enfermait l'éditeur d'annotation sur une seule page.
- Le curseur se décalait du tracé une fois zoomé.
