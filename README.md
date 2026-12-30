<p align="center">
  <img src="docs/logo.png" alt="Logo Suguru Creator" width="128" height="128">
</p>

# Suguru Creator

**L'application de bureau dédiée à la création de jeux Roblox avec des agents IA.**

Tu décris ton jeu, des agents IA travaillent dans leurs terminaux, et tu gardes la main : tu vois ce qu'ils font, tu valides les visuels, et tu décides quand envoyer vers Roblox.

> **Ce dépôt ne contient pas le code source.** Le code de Suguru Creator est privé. Ici se trouvent uniquement les versions installables de l'application.

> **Accès réservé.** La connexion avec Discord est obligatoire au lancement, et seuls les comptes autorisés par l'auteur peuvent utiliser l'application.

![Accueil : les projets](docs/captures/accueil.png)

## Des agents IA au travail sur ton jeu

- Lance **Claude Code**, **Codex**, **Google Antigravity**, **Grok** ou **OpenCode** dans des terminaux intégrés, avec tes propres comptes.
- Les agents écrivent le code du jeu, qui est compilé puis envoyé vers **Roblox Studio**.
- **Agent chef** : donne un gros travail à un agent, il le découpe en étapes, les fait et les vérifie. Tu peux lui demander de repasser une à trois fois sur les points faibles.
- Des compétences écrites pour Suguru Creator (game design, équilibrage, monétisation, interface…) guident les agents.

## La carte de ton jeu

Les systèmes du jeu (interface, sauvegardes, multijoueur, monétisation, sécurité côté serveur…) sur une même carte.

![Carte des systèmes du jeu](docs/captures/carte.png)

## L'Atelier : miniatures, icônes, images, 3D et sons

- Demande une création, compare les variantes, puis **accepte ou fais refaire** : rien n'entre dans le jeu sans ta validation.
- Les images sont comptées sur le forfait du compte ChatGPT que tu relies.

![Atelier de création](docs/captures/atelier.png)

## Mon jeu : de la page Roblox aux joueurs

Page du jeu, statistiques, boutique, versions, tests, joueurs, réglages, wiki et Discord, réunis dans un seul onglet.

![Mon jeu](docs/captures/mon-jeu.png)

## La bibliothèque

Tes assets, les ressources communautaires et ceux de ton équipe, rangés par catégorie : icônes, modèles 3D, interface, effets visuels, animations, musique…

![Bibliothèque](docs/captures/bibliotheque.png)

## Publication sous contrôle

Ton code part dans Studio ; le jeu en ligne garde sa version tant que tu ne publies pas. L'application suit l'état de Studio et l'historique des mises en ligne.

![Panneau Publication](docs/captures/publication.png)

## Et aussi

- **Notes** par projet, avec images, envoyables à un agent.
- **Équipe** : des projets partagés à plusieurs.
- **Dictée vocale locale** : le son reste sur ton ordinateur.
- Plusieurs thèmes, palette de commandes (`Ctrl+K`), aide intégrée consultable hors ligne.

## Ce qu'il te faut

| | |
|---|---|
| Ordinateur | Windows 10 ou 11, 64 bits |
| Accès | Un compte Discord autorisé par l'auteur |
| Jeu | Roblox Studio et un compte Roblox |
| Agents | Un compte ou un abonnement chez le ou les fournisseurs des agents que tu utilises |
| Images (facultatif) | Un compte ChatGPT |
| Publication depuis l'application (facultatif) | Une clé Roblox Open Cloud, gardée sur ton PC |

Les abonnements des agents ne sont pas fournis avec l'application.

## Installation

### Le plus simple : l'installateur

Télécharge **`Suguru-Creator-Setup.exe`** dans les fichiers de la [dernière version](https://github.com/SuguruFPS/Suguru-Creator-Releases/releases/latest), double-clique et choisis le dossier. WebView2 est installé s'il manque, et la désinstallation se fait dans Paramètres > Applications.

La version n'est pas signée : Windows SmartScreen peut avertir (« Informations complémentaires » puis « Exécuter quand même »).

**Mises à jour** : l'application vérifie au lancement s'il existe une version plus récente. L'installation se fait sur ton clic, en gardant tes projets.

### Avec PowerShell

```powershell
[Net.ServicePointManager]::SecurityProtocol = 'Tls12'
iwr https://github.com/SuguruFPS/suguru-creator-releases/releases/latest/download/install.ps1 -OutFile $env:TEMP\suguru-install.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File "$env:TEMP\suguru-install.ps1" -Dir "D:\Suguru Creator"
```

Le script vérifie l'empreinte SHA-256 de l'archive, installe dans le dossier choisi et crée `Lancer Suguru Creator.bat`.

### Depuis cmd.exe

```bat
curl.exe -L --fail -o "%TEMP%\suguru-install.ps1" https://github.com/SuguruFPS/Suguru-Creator-Releases/releases/latest/download/install.ps1 && powershell -NoProfile -ExecutionPolicy Bypass -File "%TEMP%\suguru-install.ps1" -Dir "D:\Suguru Creator" -Repo SuguruFPS/Suguru-Creator-Releases
```

### Installation manuelle

Télécharge `suguru-creator-windows-x64.zip`, vérifie son SHA-256 avec `SHA256SUMS.txt`, puis extrais-le.

Si le téléchargement par script échoue, télécharge `suguru-creator-windows-x64.zip`, `SHA256SUMS.txt` et `install.ps1` dans un même dossier, puis :

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "D:\Suguru Creator\telechargements\install.ps1" -Dir "D:\Suguru Creator" -LocalDir "D:\Suguru Creator\telechargements"
```
