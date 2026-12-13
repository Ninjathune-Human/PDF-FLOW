<p align="center">
  <img src="banner.svg" alt="Atelier PDF" width="100%">
</p>

# Atelier PDF

**[Ouvrir l'application · Open the app](https://ninjathune-human.github.io/PDF-FLOW/)**

## Français

Retoucher un PDF sans rien installer ni rien envoyer. Organiser et fusionner des pages, recadrer, pivoter, annoter, masquer, rechercher, reconnaître le texte d'un scan, déverrouiller, compresser, imprimer, convertir entre Word et PDF (bêta) : tout se fait dans le navigateur, sur PC, iPad et iPhone, à la souris, au doigt et au stylet.

**Principes**

- Local : aucun fichier ni mot de passe ne quitte l'appareil. Pas de compte, pas de serveur.
- Non destructif : les modifications restent en attente et ne s'appliquent qu'à l'enregistrement. Le vectoriel est conservé, sauf sur une page portant un masque, rastérisée pour que la zone masquée disparaisse vraiment.
- Un seul fichier, `atelier-pdf.html`, sans build : les bibliothèques arrivent du CDN à version figée.
- Installable et utilisable hors ligne depuis l'adresse publiée (`manifest.json`, `sw.js`).
- Mode d'emploi de l'éditeur : [`MODE-EMPLOI.md`](MODE-EMPLOI.md). Conventions : [`CLAUDE.md`](CLAUDE.md). Historique : [`CHANGELOG.md`](CHANGELOG.md).

## English

Edit a PDF without installing or uploading anything. Organise and merge pages, crop, rotate, annotate, redact, search, recognise text in scans, unlock, compress, print, convert between Word and PDF (beta): everything runs in the browser, on PC, iPad and iPhone, with mouse, finger or stylus.

**How it works**

- Local: no file or password leaves the device. No account, no server.
- Non-destructive: edits stay pending and are applied only when saving. Vector content is kept, except on a page carrying a redaction, which is rasterised so the hidden area is truly gone.
- One file, `atelier-pdf.html`, no build step: libraries load from a CDN at pinned versions.
- Installable and usable offline from the published address (`manifest.json`, `sw.js`).
- Editor guide, in French: [`MODE-EMPLOI.md`](MODE-EMPLOI.md). Conventions: [`CLAUDE.md`](CLAUDE.md). Changelog: [`CHANGELOG.md`](CHANGELOG.md).

## Licences · Licenses

Atelier PDF : [MIT](LICENSE). Les composants ci-dessous gardent leur propre licence · The components below keep their own license.

| Composant · Component | Licence · License |
|---|---|
| [pdf-lib](https://pdf-lib.js.org/) 1.17.1, [@pdf-lib/fontkit](https://github.com/Hopding/fontkit) 1.1.1 | MIT |
| Icônes · Icons : [Phosphor Icons](https://phosphoricons.com/) 2.1.1 | MIT |
| [pdf.js](https://mozilla.github.io/pdf.js/) 3.11.174 | Apache 2.0 |
| [qpdf-wasm](https://github.com/neslinesli93/qpdf-wasm) 0.3.1, [qpdf](https://qpdf.readthedocs.io/) | ISC, Apache 2.0 |
| [tesseract.js](https://tesseract.projectnaptha.com/) 5.1.1 | Apache 2.0 |
| [docx-preview](https://github.com/VolodymyrBaydalka/docxjs) 0.4.1 | Apache 2.0 |
| [JSZip](https://stuk.github.io/jszip/) 3.10.1 | MIT ou · or GPL v3 |
| Geist, Geist Mono, Arimo, Tinos, Carlito, Source Sans 3 ([Fontsource](https://fontsource.org/)) | OFL 1.1 |
| DejaVu Sans ([Fontsource](https://fontsource.org/)) | Bitstream Vera, domaine public · public domain |
| Liberation Sans Narrow, [`fonts/`](fonts/) | GPL v2 + exception de police · font exception |
