<p align="center"><img src="captures/logo.png" alt="" width="96"></p>

<h1 align="center">Margo</h1>

<p align="center"><strong>De nouvelles pages pour votre reMarkable.</strong><br>
Vos propres pages et toute votre bibliothèque.<br>
Windows et Linux · reMarkable 1 et 2</p>

<p align="center"><a href="https://github.com/OhtnaStudio/Margo/releases/latest"><strong>Télécharger Margo pour Windows ou Linux</strong></a></p>

## Utiliser Margo

### Envoyer un PDF

Glissez un PDF, un EPUB ou une image sur la fenêtre : il part sur la tablette.
Créez des dossiers, renommez, épinglez, recherchez, exportez.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="dessins/envoyer_sombre.svg">
    <img src="dessins/envoyer_clair.svg" alt="Dessin : un fichier part vers la tablette" width="860">
  </picture>
</p>

### Choisir une page

Vos propres pages et l'écran de veille.

### Sauvegarder la tablette

La sauvegarde est chiffrée ; notez sa clé de secours.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="dessins/sauvegarde_sombre.svg">
    <img src="dessins/sauvegarde_clair.svg" alt="Dessin : une sauvegarde chiffrée, un dossier fermé par un cadenas" width="860">
  </picture>
</p>

### Feuilleter un livre

Les premières pages d'un EPUB s'ouvrent dans Margo.

## Installation

1. **Téléchargez** `install_margo.exe` (Windows) ou le paquet `.deb` (Linux) depuis la [dernière version](https://github.com/OhtnaStudio/Margo/releases/latest).
   L'empreinte SHA-256 est indiquée dans chaque version.
2. **Lancez-le.** Windows peut afficher « Windows a protégé votre ordinateur », car Margo est signé avec le certificat personnel de son auteur :
   « Informations complémentaires », puis « Exécuter quand même ». Aucun droit administrateur n'est demandé.
   Sous Ubuntu, Debian ou Linux Mint : `sudo apt install ./margo_*_all.deb`
3. **Branchez** la tablette en USB et saisissez une seule fois son mot de passe, affiché dans Paramètres › Aide › Copyrights et licences.
   Le Wi-Fi peut ensuite remplacer le câble, sur le même réseau.

## Prérequis

- Windows 10 (2004 ou plus) ou Windows 11, avec OpenSSH ; ou Ubuntu 22.04, Debian 12 ou plus récent.
- Une reMarkable 1 ou 2. Testé sur reMarkable 2, logiciel 3.28.0.172.

## Vos données

Aucun compte, aucun cloud, aucune télémétrie. Voir [PRIVACY.md](PRIVACY.md).

## Licence et contact

Logiciel propriétaire : [LICENSE.md](LICENSE.md) · [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)<br>
Questions : [apps@ohtna.fr](mailto:apps@ohtna.fr) · Licences : [licence@ohtna.fr](mailto:licence@ohtna.fr)

Projet indépendant. « reMarkable » est une marque de reMarkable AS.

Application réalisée par Anthony BELKACEM EI, assistée par IA : Claude Code (Anthropic).

<p align="center"><em>Margo, la marge est à vous.</em></p>
