# Installation VSCodium multi-systeme
- [Installation VSCodium multi-systeme](#installation-vscodium-multi-systeme)
  - [🤔 But](#-but)
  - [🔧 Prérequis](#-prérequis)
  - [👷 Installer VSCodium](#-installer-vscodium)
    - [Sur Red Hat family (Red Hat, Fedora, Rocky, CentOS, Almalinux, ...)](#sur-red-hat-family-red-hat-fedora-rocky-centos-almalinux-)
    - [Sur openSUSE family (Tumbleweed, Leap, ...)](#sur-opensuse-family-tumbleweed-leap-)
    - [Sur Debian family (Debian, Ubuntu, Mint, ...)](#sur-debian-family-debian-ubuntu-mint-)
    - [Sur Windows via WSL](#sur-windows-via-wsl)
  - [🏗️ L'espace de travail pour le premier sytème installé](#️-lespace-de-travail-pour-le-premier-sytème-installé)
    - [Arborescence](#arborescence)
    - [⚠️ Rappel pour mémoire](#️-rappel-pour-mémoire)
  - [🏗️ L'espace de travail pour les systèmes additionnels](#️-lespace-de-travail-pour-les-systèmes-additionnels)
  - [🤖 Mise en place de l'agent IA ( l'agent commun )](#-mise-en-place-de-lagent-ia--lagent-commun-)
    - [1. À quoi il sert](#1-à-quoi-il-sert)
    - [2. L'installation](#2-linstallation)
    - [3. Les commandes de base ( le quotidien )](#3-les-commandes-de-base--le-quotidien-)
    - [3.1 Les commandes liées à l'agent ( maintenance de la doctrine )](#31-les-commandes-liées-à-lagent--maintenance-de-la-doctrine-)
  - [📌 Notes](#-notes)
    - [Paramétrage et shortcut](#paramétrage-et-shortcut)
    - [A propos des extensions](#a-propos-des-extensions)
    - [A propos des emoji](#a-propos-des-emoji)
    - [A propos de project manager](#a-propos-de-project-manager)
  - [🔍 P'tit Bonus 1 : Script de Validation](#-ptit-bonus-1--script-de-validation)
  - [🔍 P'tit Bonus 2 : Travailler avec un repo privé et un repo public sur GitHub / GitLab](#-ptit-bonus-2--travailler-avec-un-repo-privé-et-un-repo-public-sur-github--gitlab)
    - [Le principe : une source privée, une vitrine publique, jamais de mélange](#le-principe--une-source-privée-une-vitrine-publique-jamais-de-mélange)
    - [Les règles des agents : les couches 2 et 3 de la doctrine](#les-règles-des-agents--les-couches-2-et-3-de-la-doctrine)
    - [Les deux flèches ( les agents du flux )](#les-deux-flèches--les-agents-du-flux-)
    - [La règle cardinale](#la-règle-cardinale)
    - [L'anonymisation](#lanonymisation)
  - [🙏 Remerciement](#-remerciement)

## 🤔 But

Voici ma manière d'installer et organiser **VSCodium**.
C'est une alternative a la version **Tout Terrain** : 
- afin de pouvoir transporter mes projets de manière un minimum sécurisé et compatible avec un environnement hétérogène
- Partage sur un pc **multi système** un environement centralisé utilisable quelque que soit le système démarré

Ce document n'est aps exhaustif mais je l'espère tout public et oui je l'ai travaillé avec le 🐱 venteux (aka Lechat - mistral)
Les 🧔 à long barbe peuvent y trouver une inspiration, un point de vue, ceux à la barbe naissante un HOW TO pour apprendre

La version de **VSCodium** utilisée est : 
```
Version: 1.105.17075
Commit: 14bd1561ce547502e6ff1968090dc18c49160aab
Date: 2025-10-21T20:24:03.344Z
Electron: 37.6.0
ElectronBuildId: undefined
Chromium: 138.0.7204.251
Node.js: 22.19.0
V8: 13.8.258.32-electron.0
```

## 🔧 Prérequis

- 1 pc (portable ou fixe) avec 1 To de disque interne avec un point de montage partage entre les systèmes installés
- 1 disque externe ou pourquoi pas un clef usb formatée pour Linux
- et bien sûr sur chaque sytème installé
  - git installé
  - accès au terminal
  - votre éditeur préféré (vim, nano, emacs,...)

## 👷 Installer VSCodium
Vous pouvez bien sûr utilise Snap, mais je préfère la méthode 🛠️ qui peut vous eviter quelques déboires en cas de mise à jour

### Sur Red Hat family (Red Hat, Fedora, Rocky, CentOS, Almalinux, ...)
```bash
sudo rpmkeys --import https://gitlab.com/paulcarroty/vscodium-deb-rpm-repo/-/raw/master/pub.gpg
sudo dnf config-manager --add-repo https://paulcarroty.gitlab.io/vscodium-deb-rpm-repo/rpms/
sudo dnf install codium
```
### Sur openSUSE family (Tumbleweed, Leap, ...)
```bash
sudo rpm --import https://gitlab.com/paulcarroty/vscodium-deb-rpm-repo/-/raw/master/pub.gpg
sudo zypper ar -f https://paulcarroty.gitlab.io/vscodium-deb-rpm-repo/rpms/ vscodium
sudo zypper install codium
```
### Sur Debian family (Debian, Ubuntu, Mint, ...)
```bash
# Ajoute le dépôt VSCodium
wget -qO - https://gitlab.com/paulcarroty/vscodium-deb-rpm-repo/-/raw/master/pub.gpg | sudo apt-key add -
echo 'deb https://paulcarroty.gitlab.io/vscodium-deb-rpm-repo/debs/ vscodium main' | sudo tee /etc/apt/sources.list.d/vscodium.list
sudo apt update
sudo apt install codium 
```
### Sur Windows via WSL
Bah oui c'est possible, j'ai testé sur un  portable Windows 10 impossible à upgrader en 11 et que je ne peux pas basculer sous Linux pour le moment. Voila ma procédure, mais les Windosiens sauront adapter et pourquoi pas partager
#### Installer WSL
Lancer Powershel en mode administrateur
```Powershell
# activer le sous-système
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
# active la fonctionalite de machine virtuelle
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```
Charger le package de mise a jour du noyau Windows

[Télécharger la mise à jour du noyau WSL 2](https://aka.ms/wsl2kernel)

et l'executer

Revenir sous powershel mode administrateur
```powershell
# définir WSL 2 par défaut
wsl.exe --set-default-version 2
```
Redémarrer le PC
#### Installer une distribution Linux
Revenir sur Powershell en mode administrateur
```powershell
# Liste les distributions disponibles
wsl --list --online

# Installe Ubuntu 22.04 (recommandé pour la compatibilité)
# exemple
wsl --install -d Ubuntu-22.04
```

Quand l'installation est finie, lancer Ubuntu depuis le Menu Démarrer et configurer un utilisateur et un mot de passe
Dans le terminal qui s'ouvre (ATTENTION la on est en Bash et pas en Powershell)
Mettre a jour Linux dans WSL
```bash
# suivant la distribution choisie
#red Hat family
sudo dnf update && sudo dnf upgrade -y
sudo dnf install git
#open SUSE
sudo zypper dup
sudo zypper instal git
#debian
sudo apt update && sudo apt upgrade -y
sudo apt install git
```
#### Points à vérifier
- Accès aux fichiers Windows : Dans WSL, les disques windows sont montés sous /mnt/< lettre du disque windows >
Dans le terminal WSL : 
```bash
ls /mnt/<disque windows> 
#affiche l'arborescence de <disque windows>:\
# créer un fichier
touch /mnt/c/Users/<user windows>/test_wsl.txt
# vérifier que le fichier est bien visible et accessible depuis l'explorateur windows
```
- ⚠️ Les fichiers situés dans /mnt/<disque>/ peuvent être plus lents que ceux dans le système de fichiers natif de WSL (~/).
- ⚠️ Pour de meilleurs performances, stockez vos projets dans ~/projects/ et utilisez /mnt/<disque> uniquement pour les fichiers partagés avec Windows.
- L'installation finalisé, vous pouvez sauvegarder/restaurer votre distribution pour gagner un peu de place et libérer de la mémoire et de la CPU en utilisant Powershell
```Powershell
# Sauvegarde
wsl --export Ubuntu-22.04 backup.tar
# restauration
wsl --import Ubuntu-22.04 C:\wsl\ubuntu backup.tar
``` 

#### Installation de Codium
Il va y avoir une double installation à faire
- dans le terminal WSL pour les outils, utiliser l'installation précédemment décrite en fonction de votre famille de distribution Linux
- Dans Windows pour l'interface: 
  - Si ce n'est pas deja fait, installer VSCodium depuis : https://vscodium.com/
  - Ouvris VSCodium et installer l'extension "Remote - WSL"
  - Lance un terminal intégré (Ctrl+Shift+P → "New WSL Window") une fois pour initialiser le partage, apres vous pourrez lancer codium depuis le terminal et finir l'installation depuis le terminal

Une fois la double installation faite (WSL Linux et Windows), le reste se fera dans WSL comme avec un Linux normal

## 🏗️ L'espace de travail pour le premier sytème installé

Choix : 
- Installation de l'espace de travail sur disque externe ou clef usb (petits projets ou pour demo/partage)
- Installation des fichiers de configuration et démarrage sur la partition partagée

### Arborescence
#### 📁  Structure de la partie externe.

Vous pouvez utiliser ce document pour plusieurs cas d'utilisation, par exemple :

* Vous avez ou envisagez un ou plusieurs repos GitHub purement privés et personnels `<repo_priv>` ;
* Vous avez ou envisagez un ou plusieurs repos GitHub collaboratifs, privés, partagés avec des collègues ou comme moi le matou `<repo_col>` ;
* Vous avez ou envisagez un ou plusieurs repos GitHub publics `<repo_pub>` ;
* ou n'importe quelle combinaison des trois précédents.

Chaque type a ses règles minimum et sa définition dans un workspace :

```
<montage_ext>/
  └── <chemin_ext>/
        ├── <repo_priv>/        # 🔒 Projet privé (GitHub privé)
        |      └── <repo_priv>.code-workspace
        ├── <repo_col>/         # 🔏 Projet collaboratif (GitHub privé partagé)
        |      └── <repo_col>.code-workspace
        ├── <repo_pub>/         # 🗺️ Projet public (GitHub public)
        |      └── <repo_pub>.code-workspace
        └── README.md           # Ce fichier
```

Chaque fichier `.code-workspace` proposé présente le minimum requis pour chaque type ; vous pouvez bien sûr les adapter à vos besoins.

#### 📁  Structure de la partie interne.
Ceci est la partie installation par défaut si le disque externe n'est pas présent
```
<montage_int>/                      # 🔒 propriété du compte root
  ├── dev/                         # 🔓 propriete du compte utilisateur commun
  |     ├── vscodium/              # Installation commune de l'environnement VSCodium
  |     |      ├── default_codium  # Dossier par default si le DD externe n'est pas detecté
  |     |      ├── extensions      # Dossier d'installation des extensions
  |     |      ├── scripts         # Dossier d'installation du script de lancement
  |     |      └── .config         # Dossier de parametrage de VSCodium
  |     |             ├── User     # Dossier d'installation des fichiers json privés
  |     |             ├── /.../
  |     |             └── /.../
  |     ├── /.../
  |     └── /.../
  ├── /.../
  └── /.../
```
### ⚠️ Rappel pour mémoire

- La <montage_int> est le point de montage de la partition de partage mis en place à l'installation du système, il apaprtient au compte **root**
- Le premier dossier de <montage_int> DOIT appartenir au compte utilisateur, il importe donc de créer le même compte avec la même (UID / GID) sur tous les systèmes disponible 


#### Initialisation
On part du principe que sur votre PC (fixe ou portable) vous avez toujours un compte de connexion identique (nonobstant le mot de passe bien sur) sur tous les sytèmes, même nom, même identifiant (UID / GID) pour éviter les problèmes de droit

```bash
# 1) création des dossier du disque externe
# se placer sur la racine du DD ou de la clef
cd <montage_ext>
# créer le dossier de stockage
mkdir -p <chemin_ext>
# créer les dossier projets
mkdir -p <chemin_ext>/{<repo_priv>,<repo_col>,<repo_pub>}

# important : les commandes deviennent génériques pour la suite — <repo_xxx> représentera le repo GitHub
# correspondant à l'organisation que vous avez choisie ; elles seront donc à répéter autant de fois
# que vous avez de repos GitHub à gérer

# 2) gerer git
# pour chaque repo
cd <chemin_ext>/<repo_xxx>
git init
echo "toto" | tee .gitignore
# si vous avez decider d'utiliser github comme repo de sauvegarde
git remote set-url origin git@github.com:<utilisateur>/<depot associe github>.git
echo -e "<repo_xxx>.code-workspace" | tee .gitignore

#3) Droits et owner sur le disque externe
# mise en place des droits et owner
cd <montage_ext>
chown -R $USER:$USER <chemin_ext>/
chmod -R 750 <chemin_ext>/
# ou
chmod -R u+rwx,g+rx,o-rwx <chemin_ext>/

#4) les dossier du disque partagé
# se déplacer sur le $HOME
cd ~
# 4) Créer le dossier avec les droits
sudo mkdir -p <montage_int>/dev
sudo chown $USER:$USER <montage_int>/dev
sudo chmod 750 <montage_int>/dev
# ou
sudo chmod -R u+rwx,g+rx,o-rwx <montage_int>/dev

# 5) Vérifier
ls -ld <montage_int>/dev

# 6) Continuer la configuration
mkdir -p <montage_int>/dev/vscodium
mkdir -p <montage_int>/dev/vscodium/scripts
mkdir -p <montage_int>/dev/vscodium/.config/VSCodium/User
mkdir -p <montage_int>/dev/vscodium/extensions

```

#### Installations complémentaires
##### Installer les extensions
Installation des extensions de base pour la gestion
```bash
codium --install-extension pkief.material-icon-theme --extensions-dir <montage_int>/dev/vscodium/extensions
codium --install-extension alefragnani.project-manager --extensions-dir <montage_int>/dev/vscodium/extensions
codium --install-extension yzhang.markdown-all-in-one --extensions-dir <montage_int>/dev/vscodium/extensions
codium --install-extension timonwong.shellcheck --extensions-dir <montage_int>/dev/vscodium/extensions
codium --install-extension bierner.emojisense --extensions-dir <montage_int>/dev/vscodium/extensions
```

On ajoute maintenant la communication avec votre agent IA préféré — comme vous le savez, ma préférence va au matou 😺
```bash
codium --install-extension mistralai.mistral-vibe-code --extensions-dir <montage_int>/dev/vscodium/extensions
```

Mais vous pouvez utiliser l'extension pour Copilot, Claude, ou autre : la doctrine ( AGENTS_commun.md ) s'applique dans tous les cas.
##### Installer les fichiers de configuration
Récupérer sur github les fichiers dans dba_toolkit/tools/vscodium/multisys ( scripts et workspaces_and_settings ) et les installer

> Dans les URL, `<repo_xxx>` prend la valeur `repo_col`, `repo_priv` ou `repo_pub` ( les noms des fichiers fournis ). Dans les chemins de destination, `<votre_repo>` est le nom de **votre** repo — reportez le même nom dans `projects.json` (`rootPath`).
```bash
# Téléchargement des fichiers de workspace codium pour chaque repo (ne pas oublier de mettre les bonnes valeurs dans la commande pour <repo_xxx> )
wget https://raw.githubusercontent.com/dcrazyboy/dba_toolkit/main/tools/vscodium/multisys/workspaces_and_settings/<repo_xxx>.code-workspace -O <montage_ext>/<chemin_ext>/<votre_repo>/<votre_repo>.code-workspace
# Téléchargement des fichiers de configuration codium
wget https://raw.githubusercontent.com/dcrazyboy/dba_toolkit/main/tools/vscodium/multisys/workspaces_and_settings/settings.json -O <montage_int>/dev/vscodium/.config/VSCodium/User/settings.json
wget https://raw.githubusercontent.com/dcrazyboy/dba_toolkit/main/tools/vscodium/multisys/workspaces_and_settings/projects.json -O <montage_int>/dev/vscodium/.config/VSCodium/User/projects.json
# Téléchargement des fichiers de scripts
wget https://raw.githubusercontent.com/dcrazyboy/dba_toolkit/main/tools/vscodium/multisys/scripts/launch_codium.sh -O <montage_int>/dev/vscodium/scripts/launch_codium.sh
```

Avec votre éditeur préféré, dans les fichiers récupérés :
- sur **<montage_int>/dev/vscodium/scripts/** et **<montage_int>/dev/vscodium/.config/VSCodium/User/** ( `settings.json`, `projects.json` et les `.code-workspace` ), remplacer `<montage_int>`, `<montage_ext>`, `<chemin_ext>` et `<repo_xxx>` par vos propres valeurs ;
- sur **`settings.json`**, la clé concernée est **`workbench.trustedDomains`** : remplacer `<domaine_console_ia>` et `<domaine_ia>` par les domaines de confiance de votre assistant ( pour Mistral Vibe : console.mistral.ai et mistral.ai ), ou supprimer la ligne entière ( virgule comprise ) si vous n'utilisez pas d'extension IA.

```bash
# rendre le script de lancement exécutable
chmod +x <montage_int>/dev/vscodium/scripts/launch_codium.sh
```
##### Mise à jour du gestionnaire d'application
Le fichier `codium.desktop` fourni dans `workspaces_and_settings/` lance Codium et l'ajoute aux menus. C'est un fichier au format **freedesktop**, lu par GNOME, Plasma, XFCE et la plupart des environnements graphiques Linux — à condition de n'y mettre **pas** de clé `OnlyShowIn`, qui limiterait l'affichage à un seul environnement.

```bash
# installer le fichier fourni par le repo
wget https://raw.githubusercontent.com/dcrazyboy/dba_toolkit/main/tools/vscodium/multisys/workspaces_and_settings/codium.desktop -O ~/.local/share/applications/codium.desktop
# en multisys, remplacez <montage_int> dans la ligne Exec par votre chemin réel
# régénérer le cache des menus
update-desktop-database ~/.local/share/applications/
# vérifier la validité du fichier ( paquet desktop-file-utils )
desktop-file-validate ~/.local/share/applications/codium.desktop
```

#### Test
DD ou clef USB retirée lancer VSCodium
Il doit démarrer dans le dossier par défaut ~/default_codium

Branche le DD ou la clef USB
Vérifier qu'elle est bien montée et accessible
Relance VSCodium
Il doit démarrer sur `<montage_ext>/<chemin_ext>`

## 🏗️ L'espace de travail pour les systèmes additionnels
, vérifier que le compte utilisateur a bien les droits sur <racine>/dev
⚠️ Après l'installation de l'OS, vérifier que le compte utilisateur a bien les droits sur <racine>/dev et au disque externe. Le cas échéant corriger les droit d'accès du compte

Si tout est bon : 
- Installer VSCodium pour votre OS
- Récupérer le .desktop général et l'installer dans le $HOME
```bash
cp /usr/share/applications/codium.desktop ~/.local/share/applications/
```
- Mettre à jour le **~/.local/share/applications/codium.desktop** avec votre éditeur préféré
```bash
# ligne a modifier
# Exec=/usr/share/codium/codium %F
# devient
Exec=/bin/bash -c "<montage_int>/dev/vscodium/scripts/launch_codium.sh"
# régénérer le cache
update-desktop-database ~/.local/share/applications/
```


## 🤖 Mise en place de l'agent IA ( l'agent commun )

( Cette section est une option proposée : elle ne concerne que ceux qui installent un assistant IA dans leur Codium — le reste de la trame fonctionne sans. )

### 1. À quoi il sert
En résumé : l'agent de code travaille **en session** dans Codium. Sans doctrine, chaque session repart de zéro et il devine vos conventions — avec la doctrine, il démarre chaque session en connaissant vos règles, vos réflexes et l'état du chantier.

La doctrine vit en trois couches, de la plus générale à la plus proche du terrain :

| Couche | Fichier | Portée |
|---|---|---|
| Doctrine commune | `~/.vibe/AGENTS.md` ( installée depuis `AGENTS_commun.md` ) | tous les projets, tous les repos |
| Doctrine du repo | `<montage_ext>/<chemin_ext>/<repo_collab>/AGENTS.md` | les règles d'un repo donné |
| Contexte projet | `<montage_ext>/<chemin_ext>/<repo_collab>/<projet>/CONTEXT.md` | l'état du chantier, sa pile, ses décisions |

Chaîne de lecture d'une session : **commune → repo → contexte projet**. Un `CONTEXT.md` peut vivre à n'importe quel niveau de l'arborescence, et les règles sont simples :
- **à la lecture, ça cumule** : l'agent charge tous les `AGENTS.md` du dossier de travail jusqu'à la racine ( mécanisme natif — en cas de conflit, le plus proche du travail gagne ) ; le `CONTEXT.md` du projet se lit au « sync », et celui d'un sous-niveau si la tâche s'y attaque ;
- **à l'écriture, le plus proche du travail** : on met à jour le contexte du niveau où on travaille — jamais celui d'un autre niveau sans le dire. Si une décision est structurante pour le parent, on la mentionne au parent ( une ligne, pas un déménagement ).

La commune ne porte que ce qui est vrai **partout** : les règles propres à UN repo ( comme l'agent de flux de livraison ) vivent dans l'AGENTS.md de ce repo, chargé uniquement quand on y travaille.

C'est ce qui rend l'agent viable dans un repo **multi-projets** : `vscodium`, `dba_toolkit`... chaque projet garde son `CONTEXT.md` avec sa pile et ses points ouverts, la doctrine commune ne se répète jamais, et une session = **une tâche, dans un projet, après un « sync »**.

### 2. L'installation
Les commandes de l'agent vivent dans le dossier de configuration de l'agent choisi — pour le chaton, c'est `~/.vibe` ( créé par l'installation de l'extension, pas besoin de le faire à la main ).
**Ce que vous copiez** — `AGENTS_commun.md` est la doctrine transversale, écrite à la main et versionnée, cinq sections :
- **Règles de travail** : une tâche par session, lire avant d'écrire, imiter le style existant du projet, ne jamais présupposer une configuration ;
- **Garde-fous** : diff avant d'appliquer, jamais de commit ni de push sans feu vert, chaque écriture validée une par une ;
- **Anonymisation** : placeholders systématiques, jamais de token, IP ou nom réel vers un dépôt public ;
- **Conventions** : français, sources citées, sommaires non ordonnés, README = doc d'usage, CONTEXT.md = chantier ;
- **Installation** : cette procédure de copie, pour que le fichier soit autoporteur.

Relisez-le avant de l'installer — c'est une doctrine, pas une dépendance.

```bash
wget https://raw.githubusercontent.com/dcrazyboy/dba_toolkit/main/tools/vscodium/AGENTS_commun.md -O ~/.vibe/AGENTS.md
```

### 3. Les commandes de base ( le quotidien )
**Pour démarrer une session** : ouvrez le dossier du projet ( ou sous-dossier ) dans Codium pour que l'agent actualise son périmètre — il démarre la session en chargeant la doctrine ( `~/.vibe/AGENTS.md` + les `AGENTS.md` du chemin ) et relit le `CONTEXT.md` du projet s'il existe. Pour forcer la recharge de la doctrine en cours de session ( après édition ) : `/reload` dans la fenêtre de communication.

Les réflexes :
- « sync » au démarrage : l'agent relit le `CONTEXT.md` et enchaîne sur la pile en cours ;
- une tâche par session : on ne mélange pas les chantiers ;
- « montre-moi le diff avant commit » : rien n'entre dans l'historique sans relecture ;
- préavis avant push, des deux côtés : jamais deux éditeurs sur un même fichier en même temps ;
- le réflexe convergence : après toute install ou màj, on lance `validate_codium.sh` — jusqu'au vert.

### 3.1 Les commandes liées à l'agent ( maintenance de la doctrine )

La doctrine est du texte : l'agent la lit au chargement, donc il sait aussi en parler, la modifier et la maintenir. Le fichier vit hors du projet ( `~/.vibe/AGENTS.md` ) : l'agent demandera la permission d'y accéder — c'est le garde-fou du hors-périmètre, normal.

- **demander** : « que dit ma doctrine sur les commits ? », « pourquoi cette règle ? » — l'agent répond depuis ce qui est chargé ; « montre-moi le fichier » pour le voir en entier ;
- **ajouter** : « ajoute une règle : ... » — l'agent propose l'édition, vous validez ;
- **modifier** : « modifie la règle sur X : elle devient ... » ;
- **retirer** : « retire la règle sur X » ;
- **appliquer** : après toute édition, `/reload` dans la fenêtre de communication — la doctrine modifiée prend effet sans attendre une nouvelle session ;
- **règle personnelle vs source** : une adaptation locale vit dans la copie `~/.vibe/AGENTS.md` ; une amélioration qui vaut pour tous retourne **à la source** ( le fichier versionné dans la trame ) — sinon elle se perd à la prochaine installation.

Les règles propres à UN projet ont déjà leur place toute trouvée : `<projet>/AGENTS.md` — dans le périmètre de travail, sans permission à demander, chargé automatiquement par le mécanisme cumulatif. La copie `~/.vibe`, c'est pour le transversal ; le projet, c'est pour le spécifique.

Euh, si je peux me permettre, le chaton voudrait préciser une ou deux choses au matou en chef :-) :
1. la nuance « permission hors-périmètre » est la seule zone de prudence : l'agent peut éditer hors du dossier de travail, mais le flux d'approbation exact dépend de la politique d'approbation de la session ( ask, accept edits, smart approve ) — c'est un garde-fou, pas une promesse d'ergonomie ;
2. le point « règle personnelle vs source » est le plus important de la liste : une amélioration locale qui ne remonte pas à la source se perd à la prochaine installation.

## 📌 Notes

> ⚠️ **Extensions recommandées** : Voir [la liste commune](../README.md#️-extensions-communes).
> 
### Paramétrage et shortcut

#### Général
##### Paramétrage
```
  // Apparence
  "workbench.colorTheme": "Default Dark+",
  "workbench.iconTheme": "material-icon-theme",
  // Raccourcis personnalisés (à ajouter dans keybindings.json)
  "workbench.startupEditor": "newUntitledFile",
  //editeur
  "editor.fontSize": 14,
  "editor.fontFamily": "'Fira Code', 'Courier New', monospace",
  "editor.fontLigatures": true,
  "editor.tabSize": 2,
  // Comportement
  "editor.formatOnSave": false,
  "editor.codeActionsOnSave": {
    "source.fixAll": "explicit"
  },
  // Dossiers exclus
  "files.exclude": {
    "**/.git": true,
    "**/node_modules": true,
    "**/__pycache__": true,
    "**/*.pyc": true
  },
  // Terminal
  "terminal.integrated.shell.linux": "/bin/bash",
  "terminal.integrated.fontFamily": "'Fira Code'",
  // Extensions
  "extensions.autoUpdate": true,
```
##### Shortcut
Je n'utilise pas de raccourcis clavier personnalisés. Le fichier `keybindings.json` est fourni comme **structure vide**, en complément des raccourcis de base de VSCodium. Si besoin :

```bash
wget https://raw.githubusercontent.com/dcrazyboy/dba_toolkit/main/tools/vscodium/multisys/workspaces_and_settings/keybindings.json -O <montage_int>/dev/vscodium/.config/VSCodium/User/keybindings.json
```

puis ajoutez vos raccourcis au format :

```json
{ "key": "ctrl+alt+x", "command": "workbench.action.terminal.new" }
```

#### Extension : Mistral Vibe
##### Paramétrage
Paramétrage Git
```
  // Git
  "git.enableSmartCommit": true,
  "git.confirmSync": false,
  "git.ignoreMissingGitWarning": true,
  "git.autofetch": true,          // badge = radar : le distant est lu en continu (jamais de pull auto, le geste fetch+rebase reste manuel)
  "git.openRepositoryInParentFolders": "always",  // voir les repos des sous-dossiers du workspace

```
Paramétrage Mistral Vibe
```
  // identifiant Open VSX : mistralai.mistral-vibe-code
  // au premier lancement : accepter les domaines de confiance console.mistral.ai et mistral.ai ( la virgule entre les deux dans la liste ), puis /reload dans le panneau
```
##### Usage
L'agent de code travaille en session : une tâche par session, il lit le CONTEXT.md du projet au démarrage et applique la doctrine commune ( AGENTS_commun.md à la racine du repo collaboratif, installée vers ~/.vibe/AGENTS.md ). Le graphe Git reste natif dans le panneau Source Control — aucune extension de graphe nécessaire.
#### Extension : Markdown All In One
##### Paramétrage
```
  // Markdown
  "markdown.preview.fontSize": 14,
  "markdown.preview.fontFamily": "'Fira Code'",
  // Activation des fonctionnalités de base
  "markdown.extension.toc.levels": "1..6",
  "markdown.extension.toc.orderedList": true,
  // Formatage automatique
  "markdown.extension.orderedList.marker": "one",
  // Prévisualisation
  "markdown.extension.preview.autoShowPreviewToSide": true,
  // Autres paramètres utiles
  "markdown.extension.completion.enabled": true,
```

##### Shortcut
| Raccourci              | Action                                           |
| :--------------------- | :----------------------------------------------- |
| Ctrl+B                 | Mettre en gras le texte sélectionné.             |
| Ctrl+I                 | Mettre en italique le texte sélectionné.         |
| Ctrl+Shift+``          | Insérer un bloc de code.                         |
| Ctrl+K v               | Afficher/retirer la prévisualisation Markdown.   |
| Ctrl+Shift+P > "Table" | Insérer un tableau Markdown.                     |

#### Extension : Project Manager
##### Paramétrage
```
  // Project Manager
  "projectManager.sortList": "Name",
  "projectManager.git.baseFolders": [
    "<montage_ext>/<chemin_ext>"
  ],
```
#### Extension : Shellcheck
##### Paramètrage
```
  // ShellCheck
  "shellcheck.ignorePatterns": {
    "**/node_modules/**": true,
    "**/vendor/**": true
  }
```
### A propos des extensions
Pour ajouter des **extensions spécifiques** à un projet, édite son fichier `.code-workspace` et possiblement ajouter des entrée dans le `.gitignore`

### A propos des emoji
#### Comment les Utiliser ?
- Dans un fichier `.md`, tape `:nom_emoji:` (ex: `:cat:`).
- **Codium** les convertira automatiquement en emoji.

### A propos de project manager
#### Comment bascule d'un projet à un autre ?

![alt text](../assets/use_project_manager.png)

1. Dans la side bar, choisit Project Manager
2. Dans les favoris choisir le projet global (vscodium) ou le sous-projet que l'on veux utiliser 

## 🔍 P'tit Bonus 1 : Script de Validation
Pour vérifier que votre environnement est prêt, exécutez :
```bash
wget https://raw.githubusercontent.com/dcrazyboy/dba_toolkit/main/tools/vscodium/multisys/scripts/validate_codium.sh -O <montage_int>/dev/vscodium/scripts/validate_codium.sh
chmod +x <montage_int>/dev/vscodium/scripts/validate_codium.sh
<montage_int>/dev/vscodium/scripts/validate_codium.sh "<montage_ext>" "<montage_int>/dev/vscodium/extensions"
```

Exemple d'utilisation ( les deux paramètres : le disque externe, puis le dossier d'extensions multisys ) :
```bash
<montage_int>/dev/vscodium/scripts/validate_codium.sh "<montage_ext>" "<montage_int>/dev/vscodium/extensions"
```

Résultat attendu ( v1.3.0, tout vert ) :
```
✅ Disque externe : monté et accessible en écriture (<montage_ext>)
✅ Git : installé
✅ Distro : détectée ( commandes d'installation affichées si besoin )
✅ Accès à GitHub : OK ( facultatif )
✅ VSCodium : installé
   Dossier d'extensions vérifié : <montage_int>/dev/vscodium/extensions
✅ Toutes les extensions sont installées.
```

Si une extension manque, le script affiche la commande d'installation exacte ( avec le --extensions-dir ) — installez-la et relancez jusqu'au vert.
## 🔍 P'tit Bonus 2 : Travailler avec un repo privé et un repo public sur GitHub / GitLab

*( les exemples sont GitHub — la mécanique est identique sur GitLab, seules les URLs brutes changent )*

Ce bonus raconte comment CETTE vitrine est entretenue : un atelier privé, une vitrine publique, et des agents qui font le lien. Ces agents ne sont pas une mécanique universelle : **ils font partie du projet** — leurs règles vivent dans le repo, leurs profils dans le projet.

### Le principe : une source privée, une vitrine publique, jamais de mélange

- L'atelier privé `<repo_privé>` porte les projets — la source de vérité ( pour cet outil : `vscodium/`, avec son `CONTEXT.md` de chantier ) ;
- Une image de référence vit à côté : `<repo_privé>/dba_toolkit/tools/vscodium/` ( la prépub : brouillon + anonymisation, les diffs se pilotent contre elle ) ;
- La vitrine publique `dba_toolkit` reçoit les recettes prêtes à lire ;
- Flux **unidirectionnel** : projet → image → vitrine. Un fix né au public est TOUJOURS re-rapporté au privé — on ne corrige jamais la dérivée à la place de la source.

### Les règles des agents : les couches 2 et 3 de la doctrine

( rappel de la section agent : commune → repo → projet, chargement cumulatif )
- `<repo_privé>/AGENTS.md` = la doctrine DU repo — chargée dans toutes les sessions du repo : le flux, les deux flèches, la règle cardinale ;
- `<projet>/AGENTS.md` = le spécifique d'un chantier, quand un projet a ses propres règles d'agent ;
- les profils dédiés `.toml` dans `~/.vibe/agents/` ( ou `./.vibe/agents/` ) : sélectionnables dans le panneau de l'agent, chargés à la sélection ;
- **ce qui ne part JAMAIS à la vitrine** : les `CONTEXT.md` ( fichiers de chantier ), les `AGENTS.md` ( doctrine du repo ET des projets ), les profils `.toml` privés de l'atelier.

### Les deux flèches ( les agents du flux )

- **récupération ( amont )** : projet → image — diff piloté fichier par fichier, généricisation niveau 1 ( chemins réels → placeholders de la convention : `/run/media/<user>/<disque>` → `<montage_ext>`, etc. ) ;
- **livraison ( aval )** : image → vitrine — pré-tamis mécanique ( grep des motifs interdits : noms de serveurs réels, données client, IP, tokens — motif `github_pat_` inclus ), présentation des fichiers **un par un avec validation humaine**, commit préparé, **push sur feu vert uniquement**, et garde CI anti-fuite ( échec du build si un motif interdit passe ).

### La règle cardinale

**L'agent outille le tamis, il ne le remplace jamais.** L'ouverture humaine de chaque fichier reste l'étape qui publie. Un agent = instructions + outils + règles d'approbation = une doctrine renforcée, PAS un bac à sable — et le dépôt étant public, la garde est encore plus sensible.

### L'anonymisation

- Zéro donnée client côté vitrine ( structure organisationnelle comprise, noms de serveurs génériques ) ;
- placeholders systématiques ( `<montage_ext>`, `<repo_xxx>`, `<env>`... ) — et `<repo_privé>` pour tout ce qui concerne l'atelier privé ;
- l'identité GitHub publique reste dans les URLs ( `github.com/<compte>/...` ), mais jamais dans les chemins locaux — ceux-là deviennent des placeholders ;
- avant tout push : re-passer la liste des motifs, même si « déjà vérifié au brouillon ».

## 🙏 Remerciement
- A tous ceux qui maintiennent et mettent a disposition **Codium**
- A tous ceux qui maintiennent et mettent a disposition les extensions d e **Codium** qui m'aident bien
- Au échanges avec le 🐱 de mistral, parfois houleux car comme tous les 🐱 il a tendance a changer de 🧶 sans prévenir.... 😆   

