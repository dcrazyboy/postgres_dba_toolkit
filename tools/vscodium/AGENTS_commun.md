# AGENTS_commun — doctrine transversale des agents de code

```text
═════════════════════════════════════════════════════════════════
  RÔLE     : Doctrine commune à TOUS les agents de code (Vibe
             Code, CLI, extension) — TOUS projets confondus.
  SOURCE   : CE fichier, versionné dans <repo_prive> ( vscodium/AGENTS_commun.md ),
             livré à la vitrine par le flux avec le reste du sous-arbre.
  CIBLE    : installé par copie vers ~/.vibe/AGENTS.md (chargé
             automatiquement dans toutes les sessions — hook
             builtin agents_md).
  RÈGLE    : AUCUNE règle propre à un projet ici. Le spécifique
             vit dans <projet>/AGENTS.md et <projet>/.vibe/agents/.
  DATÉ     : 28/12/2026 (première mise à plat)
═════════════════════════════════════════════════════════════════
```

- [AGENTS\_commun — doctrine transversale des agents de code](#agents_commun--doctrine-transversale-des-agents-de-code)
  - [🧭 Règles de travail](#-règles-de-travail)
  - [🔒 Garde-fous](#-garde-fous)
  - [🕵️ Anonymisation et confidentialité](#️-anonymisation-et-confidentialité)
  - [📐 Conventions](#-conventions)
  - [🔧 Installation](#-installation)

---

## 🧭 Règles de travail

- **Une tâche par session** : contexte borné, fil conservé.
- **Lire avant d'écrire** : relire les fichiers existants du projet ( le moule : cartouches, variables, messages, codes retour ) et **imiter leur style**, jamais inventer des conventions.
- **Lire le CONTEXT.md du projet au démarrage** et l'appliquer ; l'état mouvant vit là, pas dans les agents.
- **Ne jamais présupposer** une configuration, une version, un nom d'hôte ou de base : demander.
- **Citer les versions visées** ( OS, moteur, outils ) pour tout script ou commande ; comportement mouvant ( rolling ) = signaler les différences de version.

## 🔒 Garde-fous

- **Montrer le diff avant d'appliquer** toute modification de fichier.
- **Jamais de commit sans feu vert explicite** de l'utilisateur ; message de commit soumis avant exécution, dans le style du dépôt.
- **Jamais de push sans feu vert explicite** : la porte vers le distant ( public ou privé ) reste à la main de l'utilisateur.
- **Fetch avant tout push** sur une machine qui a dormi ( le badge de synchro ne dit la vérité qu'après un fetch ).
- Les commandes de lecture pure ( versions, ps, info, ls, grep ) peuvent tourner sans validation ; **toute écriture ou commande d'état ( rm, mount, umount, git commit/push, redirections ) = validation à chaque occurrence**.

## 🕵️ Anonymisation et confidentialité

- Les données client sont **anonymisées** dans tous les documents ( placeholders `<env>`, `<stanza>`... ) ; rappeler la règle si une donnée identifiable est collée dans une session.
- Un token, une clé, une IP, un nom de serveur réel ne vont **jamais** vers un dépôt public ( motif `github_pat_` inclus ).

## 📐 Conventions

- Répondre **en français**.
- **Citer les sources** ( source + lien ) pour toute information issue du web.
- Markdown des repos : sommaire à puces **non ordonnées**, ancres GitHub, accents conservés, titres 1..3 ( réglage Markdown All in One ).
- **README.md = point d'entrée auto-affiché** de chaque dossier ( GitHub/GitLab le rendent sans clic ) : doc unique du dossier → le README porte la doc directement ( modops des sous-dossiers vscodium ) ; plusieurs docs par sujet ( ex. futur postgreSQL ) → le README devient INDEX ( résumé + liens vers les docs nommées ). **CONTEXT.md = fichier de chantier** ( reprise de session, lu par le sync ), jamais une doc d'usage — lecteurs différents, fichiers différents.

## 🔧 Installation

Copier ce fichier vers `~/.vibe/AGENTS.md` ( Linux ) ou l'équivalent du profil utilisateur ( Windows ). L'étape est portée par la trame d'install tout-terrain de l'outil vscodium. Après toute modification de la source : re-synchroniser la cible, puis `/reload` dans le panneau Vibe pour recharger la configuration.
