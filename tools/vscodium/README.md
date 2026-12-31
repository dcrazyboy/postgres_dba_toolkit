# ⚠️ Avertissement <!-- omit in toc -->
Comme tout ici, j'ai travaillé avec Le Matou 🐱 (AKA : Lechat - Mistral AI) et bien sur ce fut épique, partir d'une 🤔 et se faire aider par un 🐈 pour arrive a une 🧶, c'est sportif et ne se fait pas en 2h comme beaucoup de DEV ou de créateurs de SAAS, que je croise, le pensent ou le disent

Ce dossier contient une proposition de solution que j'utilise et j'espère KISS (enfin pourr moi çà l'est). Vous pouvez l'utiliser tel quel ou vous en inspirer au choix
# Sommaire <!-- omit in toc -->

- [🤔 L'idée](#-lidée)
- [🔀 **Quel mode choisir ?**](#-quel-mode-choisir-)
  - [📋 **Prérequis communs**](#-prérequis-communs)
  - [🛠️ Extensions Communes](#️-extensions-communes)
- [🔧 Convention de nommage](#-convention-de-nommage)
- [🖼️ Vue d'ensemble](#️-vue-densemble)
  - [📁  Structure de la partie externe.](#--structure-de-la-partie-externe)
- [🚀 Prêt à vous lancer ?](#-prêt-à-vous-lancer-)
- [📌 Notes complémentaires](#-notes-complémentaires)



## 🤔 L'idée
J'utilise VSCode pour développer mes outils, parfois je le trouve chez les clients dans leurs Centre Logiciel (version officielle Crosoft), parfois je peux venir avec mon portable (sous Linux), parfois je suis chez moi en TT sur le PC fixe (aussi sous Linux mais d'une autre famille)

La question est donc, comment je me débrouille de manière aussi simple que possible pour accéder à mes petits secrets ou développer des projets perso ou pour mon client, récupérables  dans tous les cas, avec une connexion pas forcement simple et libre.

Cela passe par 3 axes : 
- Un compte Github avec différents repo pour mes besoins (vous êtes actuellement sur l'un d'ente eux)
- Un support externe (clef USB, DD ou dossier privé sur le pc qu'on me fourni si le RSSI a fait bloque les ports USB)
- Un support interne (le pc fourni ou je mais ce que je fais spécifiquement pour le client)

Un outils logiciel de développement ici VSCode (officiel) ou codium (version libre sans télémétrie et flicage (fonctionne sous Wintruc et Linux))

## 🔀 **Quel mode choisir ?**

  Mode               | Utilisation                                                                 | Pour qui ?                     |
 |--------------------|-----------------------------------------------------------------------------|--------------------------------|
 | [`tout_terrain/`](./tout_terrain/README.md) | **Disque externe/clef USB** : Projets transportables (demo, partage).       | Nomades, consultants.          |
 | [`multisys/`](./multisys/README.md)       | **Partition partagée** : PC multi-boot (Linux/Windows).                  | Développeurs multi-OS.        |

### 📋 **Prérequis communs**
- Git installé.
- Accès au terminal.
- Un PC (fixe ou portable).

 Mode             | Prérequis  
------------------|-------------------------------------------------------------------------------|
  `tout_terrain`  | Disque externe/clef USB formatée Linux. 
  `multisys`      | Partition partagée entre OS (ex: `/shared`) + **optionnel** : disque externe. 


### 🛠️ Extensions Communes
Toutes les configurations incluent ces extensions de base :
- **:emojisense:** : Pour ajouter des icônes sympas dans les markdown (au moin ici)
- **Material Icon Theme** : icônes par type de fichier — l'arbre devient lisible d'un coup d'œil ( .sh/.md/.json/.toml reconnaissables ).
- **Mistral Vibe** : l'agent de code IA de Mistral ( `mistralai.mistral-vibe-code` ) — le chaton dans Codium 😺
- **macros** : permet de rajoute des macro a Codium
- **Markdown All in One** : Édition avancée de Markdown.
- **Project MAnager** : Basculer entre les workspaces en 1 clic.
- **ShellCheck** : Vérification des scripts shell.

## 🔧 Convention de nommage
Dans ce document j'emploierai **Codium** pour désigne une installation officielle ou libre de VSCode
- < **montage_ext** > : point de montage **COMPLET** du disque externe, **insécable** — on substitue TOUT, d'un bloc, sans chercher de frontière
  - exemple : `/run/media/<user>/My Passport` ( chemin généré par l'auto-mount, espace comprise )
  - le retrouver : `findmnt -no TARGET /run/media/$USER/*` ou `lsblk -f` — on ne devine pas, on requête
  - ⚠️ espace dans le montage : dans un fichier **JSON** l'espace se note telle quelle ( rien à échapper, jamais `My\ Passport` ) ; dans une **commande shell** le chemin se quote ( `"/run/media/<user>/My Passport"` ). Deux mondes, deux réflexes.
- < **montage_int** > : Point de montage Linux *$HOME** ou Racine Windows de l'installation du dossier de travail par défaut
  - exemple : `~` ou `$HOME` 
- < **chemin_ext** > : chemin d'installation de l'organisation externe
  - exemple : `prof\codium`
- < **chemin_int** > : chemin d'installation de l'organisation interne par défaut
  - exemple : `default_codium`
- < **repo_priv** > : dossier contenant le repos git associe au repos privé de github
  - exemple : `perso` ou votre username
- < **repo_col** > : dossier contenant le repos git associe au repos collaboratif de github (par exemple pour permettre au 🐱 de mettre son museau et valider)
  - exemple : nom du projet partage ou le chat IA avec qui vous collable `lecaht_work`
- < **repo_pub** > : dossier contenant le repos git associe au repos public de github (celui ou vous me lisez)
  - exemple : `postgreSQL` ou `dba_toolkit`

Vous avez donc une configuration **hybride** pour VSCodium, optimisée pour :
- **Travailler sur plusieurs projets Git** en isolation, un par < **repos_piv** >.
- **Basculer facilement** entre un contexte global et des workspaces dédiés.
- **Partager des fichiers** entre repository (ex: SQL, scripts, docs, ...) en vous plaçant sur < **montage_ext** >< **chemin_ext** > avant de vous remettre en mode isolé.
---

## 🖼️ Vue d'ensemble
### 📁  Structure de la partie externe.
```
<montage_ext>/
  └── <chemin_ext>/
        ├── <repo_priv>/        # 🔒 Projet privé (GitHub privé)
        |      └── <repo_priv>.code-workspace
        ├── <repo_col>/         # 🔏 Projet collaboratif (GitHub privé/public)
        |      └── <repo_col>.code-workspace
        ├── <repo_pub>/          # 🗺️ Projet public (GitHub public)
        |      └── <repo_pub>.code-workspace
        └── README.md           # Ce fichier
```


---

## 🚀 Prêt à vous lancer ?

⚠️ **Pour votre sécurité avant de vous faire 🔫**, une ou deux recommendations pour la route : 
- Pour faciliter la personnalisation, utilisez des variables d'environnement :
```bash
export MONTAGE_EXT="/mnt/usb_drive"
export CHEMIN_EXT="prof/vscodium"
```
- Sauvegardez vos clés SSH et tokens GitHub en lieu sûr. (par exemple dans un coffre fort informatique (Keepass, Bitwarden,...) ou réel)
- Si vous emmenez votre disque ou clef usb a l’extérieur, envisagez une solution de cryptage (ex : LUCKS sous Linux)
- ATTENTION, cette installation est prévue pour Linux. Si vous êtes un Windowsien, pourquoi ne pas en profiter pour regarder du coté de WSL et commencer à faire pousser votre barbe 😄

Désolé, je n'ai que la version non automatisée à proposer pour le moment mais même un 🧔 léger devrait s'en sortir ...

Ah ! j'oubliais, comme tout projet il évolue et avec le temps je me suis rendu compte que tout le monde n'avait pas des PC en veux-tu en voila. Je me suis demander s'il etait possible d'utiliser cette base pour un PC multi-système et que la < **montage_int** > soit partageable entre les différents systèmes installés.

**La réponse est  : OUI**

Vous trouverez : 
- La documentation d'origine [**Tout Terrain**](./tout_terrain/README.md)
- La documentation de l'alternative pour PC [**Multi Système**](./multisys/README.md)
  


---

## 📌 Notes complémentaires
- Les **paramètres communs** sont dans `settings.json` (partagés entre tous les workspaces).
- Pour ajouter des **extensions spécifiques** à un projet, édite son fichier `.code-workspace`.
- Comment bascule d'un projet à un autre ?

![alt text](./assets/use_project_manager.png)

1. Dans la side bar, choisit Project Manager
2. Dans les favoris choisir le projet global (vscodium) ou le sous-projet que l'on veux utiliser 
