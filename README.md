<p align="center"><img src="captures/logo.png" alt="" width="96"></p>

<h1 align="center">Margo</h1>

<p align="center"><strong>De nouvelles pages pour votre reMarkable.</strong><br>
20 modèles gratuits, vos propres pages, et toute votre bibliothèque.<br>
Windows, Mac et Linux · reMarkable 1, 2 et Paper Pro Move</p>

<p align="center"><a href="https://github.com/Gitnmercury/Margo-apps/releases/latest"><img src="captures/bouton_telecharger.png" alt="Télécharger Margo pour Windows, Mac ou Linux" width="380"></a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="dessins/page_sombre.svg">
    <img src="dessins/page_clair.svg" alt="Margo, le choix des modèles de page, à côté du dessin d'une tablette où s'écrit une liste, avec son stylet" width="860">
  </picture>
</p>

## Utiliser Margo

### Envoyer un PDF

Glissez un PDF, un EPUB ou une image sur la fenêtre : il part sur la tablette.
Créez des dossiers, renommez, épinglez, recherchez, exportez.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="captures/documents_court_sombre.png">
    <img src="captures/documents_court_clair.png" alt="Margo, la bibliothèque de la tablette : dossiers, recherche, import et export" width="860">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="dessins/envoyer_sombre.svg">
    <img src="dessins/envoyer_clair.svg" alt="Dessin : un fichier part vers la tablette" width="860">
  </picture>
</p>

### Choisir une page

20 modèles gratuits (lignes, carreaux, planning, journal), vos propres pages et l'écran de veille.

### Sauvegarder la tablette

La sauvegarde est chiffrée ; notez sa clé de secours.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="dessins/sauvegarde_sombre.svg">
    <img src="dessins/sauvegarde_clair.svg" alt="Dessin : une sauvegarde chiffrée, un dossier fermé par un cadenas" width="860">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="captures/tablette_sombre.png">
    <img src="captures/tablette_clair.png" alt="Margo, onglet Tablette : connexion et sauvegarde" width="860">
  </picture>
</p>

Pour restaurer, cochez ce qui doit revenir. Rien n'est remplacé ni supprimé sur la tablette.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="captures/restaurer_sombre.png">
    <img src="captures/restaurer_clair.png" alt="Contenu d'une sauvegarde : documents à cocher avant restauration" width="560">
  </picture>
</p>

### Feuilleter un livre

Les premières pages d'un EPUB s'ouvrent comme un livre : sommaire, recherche, taille du texte,
papier clair, sépia ou sombre.

<p align="center"><img src="captures/situation_lecture.png" alt="Le lecteur EPUB de Margo : couverture et sommaire, puis deux pages en sépia" width="860"></p>

## Installation

1. **Téléchargez** `install_margo.exe` (Windows), l'image disque `.dmg` (Mac) ou le paquet `.deb` (Linux) depuis la [dernière version](https://github.com/Gitnmercury/Margo-apps/releases/latest).
   L'empreinte SHA-256 est indiquée dans chaque version.
2. **Lancez-le.** Windows peut afficher « Windows a protégé votre ordinateur », car Margo est signé avec le certificat personnel de son auteur :
   « Informations complémentaires », puis « Exécuter quand même ». Aucun droit administrateur n'est demandé.
   Sous Ubuntu, Debian ou Linux Mint : `sudo apt install ./margo_*_all.deb`<br>
   Sur Mac : ouvrez `margo_1.3.0_mac.dmg`, glissez Margo dans Applications, puis éjectez le disque.<br>
   Premier lancement sur Mac : Margo n'est pas notarisée par Apple (elle est signée avec un certificat local, «&nbsp;Margo&nbsp;Local&nbsp;») et
   macOS annonce qu'il ne peut pas la vérifier. Cliquez sur « Terminer » (pas sur « Placer dans la corbeille »), puis ouvrez
   Réglages Système › Confidentialité et sécurité et, à la ligne qui nomme Margo, « Ouvrir quand même ». Confirmez : une seule fois suffit.
3. **Branchez** la tablette en USB et saisissez une seule fois son mot de passe, affiché dans Paramètres › Aide › Copyrights et licences.
   Le Wi-Fi peut ensuite remplacer le câble, sur le même réseau.

<p align="center"><img src="captures/premiere_connexion.png" alt="Première connexion : où trouver le mot de passe de la tablette et où le saisir" width="720"></p>

L'Aide réunit le guide, les raccourcis, le diagnostic et « Contactez-nous ».

<p align="center"><img src="captures/aide.png" alt="L'Aide de Margo, par onglets : guide, raccourcis, diagnostic, contact" width="720"></p>

## Prérequis

- Windows 10 (2004 ou plus) ou Windows 11, avec OpenSSH ; un Mac Apple Silicon (M1 ou plus récent, pas les Mac Intel) sous macOS 26 ou plus ; ou Ubuntu 22.04, Debian 12 ou plus récent.
- Une reMarkable 1 ou 2. Testé sur reMarkable 2, logiciel 3.28.0.172.
- Paper Pro Move : écrans de veille seulement, pour l'instant.

## Vos données

Aucun compte, aucun cloud, aucune télémétrie. Voir [PRIVACY.md](PRIVACY.md).

## Margo Pro

- 75 modèles de page supplémentaires et des écrans de veille Pro.
- Word, RTF, ODT et texte convertis en PDF (avec Microsoft Word ou LibreOffice sous Windows, LibreOffice sous Linux ; sans autre application sur Mac).
- Reconnaissance du texte imprimé (sous Linux : `tesseract-ocr` et `tesseract-ocr-fra`).

<sub>Application gratuite avec achats intégrés.</sub>

## Licence et contact

Logiciel propriétaire : [LICENSE.md](LICENSE.md) · [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)<br>
Questions : [apps@ohtna.fr](mailto:apps@ohtna.fr) · Licences : [licence@ohtna.fr](mailto:licence@ohtna.fr)

Projet indépendant. « reMarkable » est une marque de reMarkable AS.

Application réalisée par Anthony BELKACEM EI, assistée par IA : Claude Code (Anthropic).

<p align="center"><em>Margo, la marge est à vous.</em></p>
