# CLAUDE.md

Ce fichier guide Claude Code (claude.ai/code) lorsqu'il travaille sur le code de ce dépôt.

## Projet

Un site statique Hugo, destiné à servir de portfolio d'architecture (« portfolio-archi »). Le projet démarre : `content/`, `layouts/`, `assets/`, `data/`, `i18n/` et `static/` sont encore vides, et `hugo.toml` contient encore des valeurs provisoires (`baseURL = 'https://example.org/'`, `title = 'My New Hugo Project'`).

Le thème est **Ananke** (`github.com/gohugo-ananke/ananke/v2`), importé comme **module Hugo** via `[[module.imports]]` dans `hugo.toml` et figé dans `go.mod`/`go.sum` (chemin du module `github.com/adperraud/portfolio-archi`). Il n'est pas dans `themes/` (ce dossier est vide) : Hugo le télécharge dans son cache de modules. Go doit donc être dans le PATH (Go 1.27 est installé). Pour personnaliser le thème, copier le template d'Ananke au même chemin dans le dossier `layouts/` du projet plutôt que de modifier le cache de modules.

Dépôt Git sur la branche `main`, qui suit `origin` = https://github.com/adperraud/portfolio-archi.git volontairement en HTTPS (les identifiants sont gérés par Git Credential Manager ; pas de clé SSH sur cette machine, donc ne pas passer le remote en SSH). Pas d'outillage Node/npm ni de configuration CI.

## Objectif

Un portfolio des projets d'architecture de la sœur d'Adrien. Le site doit montrer ses projets de façon rapide et condensée, puis permettre au visiteur d'ouvrir une page détaillée pour chacun.

Pages attendues :

- **Works** : une vue condensée de tous les projets (probablement une grille de vignettes avec titre). Le survol ou un premier clic sur un projet donne accès à sa page détail.
- **Détail d'un projet** (une page par projet) : textes explicatifs et photos supplémentaires (images, plans).
- **À propos** : le parcours de la sœur d'Adrien.
- **Contact** : un formulaire de contact qui demande seulement les informations essentielles (nom, e-mail, message, et éventuellement téléphone ou type de projet).

Garder le thème interchangeable : la sœur d'Adrien pourra fournir plus tard sa propre identité visuelle.

## Commandes

Hugo v0.171.0 (extended) est installé localement.

- `hugo server -D` lance le serveur de développement avec rechargement automatique sur http://localhost:1313, brouillons inclus.
- `hugo` génère le site dans `public/`. Ajouter `--minify` pour la production et `--gc` pour nettoyer les fichiers de cache inutilisés dans `resources/`.
- `hugo new content <section>/<name>.md` crée un contenu à partir de `archetypes/default.md`, qui utilise un front matter TOML (`+++`), commence avec `draft = true` et déduit le titre du nom de fichier.
- `hugo mod get -u` met Ananke à jour vers sa dernière version ; `hugo mod tidy` nettoie `go.mod`/`go.sum`. Commiter ces deux fichiers après l'une ou l'autre commande.

Il n'y a ni tests ni linters.

## Conventions

- La configuration est en TOML (`hugo.toml`) ; garder le front matter en TOML pour rester cohérent avec l'archétype.
- `public/` et `resources/` sont générés et ne doivent pas être modifiés à la main.
- Les `layouts/` du projet remplacent les templates du thème qui ont le même chemin : y placer les templates propres au site.

## Design

Le contexte produit est dans `PRODUCT.md` (public, usages, ce qui est confirmé ou à confirmer) et les choix visuels dans `DESIGN.md` (palette, typographie, composants, règles). Lire les deux avant toute modification visuelle. Les valeurs source sont les variables CSS de `maquette/tokens.css`.

`maquette/` contient la maquette HTML/CSS de la page d'accueil (ouvrir `maquette/index.html`). Elle sert de base aux templates Hugo : y copier le balisage dans `layouts/` et les variables dans `assets/`, sans y coder de couleur ni de police en dur. Les photos de `maquette/photos/` sont des substituts de Wikimedia Commons (crédits dans le pied de page), à remplacer par les vraies photos.

Les compétences de design Impeccable sont installées dans `.claude/skills/impeccable/` (commandes `/impeccable polish`, `critique`, `audit`, etc.). Pour les relancer ailleurs : `npx impeccable install`. `.claude/settings.local.json` est local et n'est pas commité.

La compétence Hallmark est aussi installée dans `.claude/skills/hallmark/` (commande `/hallmark`, licence MIT). Ses vérifications visuelles (`sloplint --render`) demandent `puppeteer-core` et un Chromium, installés à part (hors dépôt).
