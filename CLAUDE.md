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

`maquette/` contient la maquette HTML/CSS des quatre pages : `index.html`, `travaux.html`, `a-propos.html`, `contact.html`. Elle sert de base aux templates Hugo : y copier le balisage dans `layouts/` et les variables dans `assets/`, sans y coder de couleur ni de police en dur. Les photos de `maquette/photos/` sont des substituts de Wikimedia Commons (crédits dans le pied de page), à remplacer par les vraies photos.

Les compétences de design Impeccable sont installées dans `.claude/skills/impeccable/` (commandes `/impeccable polish`, `critique`, `audit`, etc.). Pour les relancer ailleurs : `npx impeccable install`. `.claude/settings.local.json` est local et n'est pas commité.

La compétence Hallmark est aussi installée dans `.claude/skills/hallmark/` (commande `/hallmark`, licence MIT). Ses vérifications visuelles (`sloplint --render`) demandent `puppeteer-core` et un Chromium, installés à part (hors dépôt).

### Maquette de référence : l'artefact Claude

La maquette la plus à jour n'est pas `maquette/` mais l'artefact de design https://claude.ai/artifact/E6WkHcAJ2azHr84GkHxztw (« Directions visuelles portfolio architecte »). `maquette/` (index, travaux, a-propos, contact en HTML responsive), `tokens.css`, `DESIGN.md` et `PRODUCT.md` ont été alignés sur l'artefact le 2026-12-20. En cas d'écart (par exemple la liste mobile des projets, absente de la maquette HTML), l'artefact l'emporte. Les templates Hugo ne sont pas commencés.

L'artefact contient, en vues ordinateur (1440 px) et mobile (390 px) : Accueil, Tous les projets, À propos, Contact, plus une planche « Design system » (couleurs, typographie, composants). Les trois directions de départ (A, B, C) sont conservées pour mémoire, la direction A « Galerie claire » est retenue.

Décisions de design validées par Adrien :

- **Identité** : Lara PERRAUD, architecte DE, HMONP, 27 ans, Atelier du Trait depuis 2023. Les textes de présentation sont à la première personne (« je »).
- **Palette adoucie** (remplace le papier bleuté et l'encre quasi noire) : crème `oklch(96.5% 0.012 85)`, crème 2 `93.5% 0.015 85` (bandes), crème 3 `90% 0.018 85` (emplacements photo), crème clair `98.5% 0.008 85`, encre charbon `30% 0.012 60`, encre 2 `42% 0.014 65`, gris `50% 0.014 70`, filet `86% 0.014 80`. Orange d'accent `68% 0.172 50` et focus `52% 0.15 48` inchangés. Alterner les fonds de section (crème, crème 2, bande charbon).
- **Typographie** : Hedvig Letters Serif (titres), Geist (texte), Cormorant Garamond 600 pour le nom dans l'en-tête (56 px ordinateur, 36 px mobile), avec « Architecte DE, HMONP, 27 ans » dessous.
- **En-tête** identique sur toutes les pages. **Pied de page** identique sur toutes les pages et vues : nom, métier, adresse et e-mail (à confirmer), icônes Instagram et LinkedIn, liens Travaux, À propos, Contact, crédits photo.
- **Accueil** : pas de bloc de phrase sous le hero ; bouton « Voir tous les projets » (contour, 44 px, flèche) sous le titre sur ordinateur, absent sur mobile. Au survol d'un projet (ordinateur) : cadre crème translucide presque de la taille de l'image avec « [Ville], [Pays] » en grand, le nom, le type, l'année de production et d'achèvement. Sur mobile : liste numérotée avec vignettes, tap pour sélectionner, bouton « Voir le projet ».
- **Tous les projets** : photos en grand sur deux colonnes (une colonne sur mobile), sous-titre simple, zoom doux de 5 % sur 1,8 s au survol.
- **À propos** : préface avec emplacement portrait, parcours (formation puis expériences), maîtres d'ouvrage sur bande sombre.
- **Contact** : nom, prénom, e-mail, téléphone (facultatif), type de projet (liste), grand champ de message ; formulaire sur une bande crème 2. L'envoi réel n'est pas branché (à traiter côté Hugo, par exemple un service de formulaires).

Ne jamais inventer de fait : lieux, années, écoles, anciens employeurs, clients, adresse, e-mail et téléphone restent en crochets « à confirmer » tant qu'Adrien ne les donne pas. Les photos de l'artefact sont des substituts Wikimedia Commons ; le projet de couvent n'a pas encore de photo.
