---
name: Portfolio d'architecte
description: Une planche d'épreuve claire où les photographies de bâtiments passent avant tout le reste.
colors:
  paper: "oklch(96.5% 0.012 85)"
  paper-2: "oklch(93.5% 0.015 85)"
  paper-3: "oklch(90% 0.018 85)"
  ink: "oklch(30% 0.012 60)"
  ink-2: "oklch(42% 0.014 65)"
  muted: "oklch(50% 0.014 70)"
  rule: "oklch(86% 0.014 80)"
  orange-construction: "oklch(68% 0.172 50)"
  focus-ring: "oklch(52% 0.15 48)"
typography:
  display:
    fontFamily: "Hedvig Letters Serif, ui-serif, Georgia, serif"
    fontSize: "3.75rem"
    fontWeight: 400
    lineHeight: 1.02
    letterSpacing: "-0.022em"
  headline:
    fontFamily: "Hedvig Letters Serif, ui-serif, Georgia, serif"
    fontSize: "3.5rem"
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: "-0.022em"
  title:
    fontFamily: "Hedvig Letters Serif, ui-serif, Georgia, serif"
    fontSize: "1.625rem"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "-0.022em"
  body:
    fontFamily: "Geist, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "Geist, ui-sans-serif, system-ui, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 500
    lineHeight: 1.55
rounded:
  card: "3px"
spacing:
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "24px"
  xl: "40px"
  2xl: "64px"
  3xl: "96px"
components:
  button-primary:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    height: "48px"
    padding: "0 24px"
  button-quiet:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    height: "48px"
    padding: "0 24px"
  button-on-ink:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
    rounded: "{rounded.card}"
    height: "48px"
    padding: "0 24px"
---

# Design System: Portfolio d'architecte

Les valeurs source vivent dans `maquette/tokens.css` (variables CSS) et `maquette/maquette.css` (composants). Le contexte produit est dans `PRODUCT.md`. Ce fichier décrit les choix et les règles ; en cas d'écart, les variables CSS font foi.

## Overview

**Creative North Star: "La planche d'épreuve"**

Le site se lit comme la planche d'épreuve d'un atelier : un papier crème, une encre charbon chaude, des photographies en couleurs vraies, tenues entre des repères de coupe comme avant impression. Un seul orange de chantier sert d'accent rare (soulignement au survol, focus). Le reste est de la typographie et des filets.

Le ton est calme et exact. Le texte est court et factuel ; les photographies portent le propos. Les repères de coupe et la trame de points rappellent le dessin d'architecte sans le singer : ils restent discrets et n'apparaissent que sur les photographies et en haut de page. Sont écartés : les effets de démonstration, les cartes ombrées, les dégradés, tout ce qui passerait avant le bâtiment.

**Key Characteristics:**
- Papier crème chaud, jamais blanc pur ; encre charbon, jamais noir franc (adouci à la demande d'Adrien, 2026-12-20).
- Une serif contemporaine pour les titres, une sans-serif neutre pour tout le reste.
- Photographies grandes, de niveau, en couleurs vraies, sans filtre.
- Un seul orange, rare : soulignement au survol et focus, jamais en aplat.
- Presque aucun mot de décoration : étiquettes en casse normale, sans capitales espacées.

## Colors

Une palette chaude de crèmes et de charbons, avec un seul accent orange.

### Primary
- **Orange de chantier** (oklch(68% 0.172 50)) : soulignement des liens au survol. Jamais en aplat, jamais en texte. Les boutons sont en contour d'encre (le bouton orange a été abandonné).

### Neutral
- **Papier d'atelier** (oklch(96.5% 0.012 85)) : fond de page.
- **Papier d'atelier, ton 2 et 3** (oklch(93.5% 0.015 85), oklch(90% 0.018 85)) : bandeaux de section et fond de chargement des photos.
- **Encre charbon** (oklch(30% 0.012 60)) : titres, texte principal, bandeau de contact.
- **Encre, ton 2** (oklch(42% 0.014 65)) : texte courant secondaire.
- **Gris d'étiquette** (oklch(50% 0.014 70)) : légendes et métadonnées.
- **Filet** (oklch(86% 0.014 80)) : séparateurs d'une ligne.
- **Anneau de focus** (oklch(52% 0.15 48)) : contour de focus clavier, visible immédiatement.

### Named Rules
**La règle de l'orange unique.** L'orange reste un accent rare et ne remplit aucune surface.

**La règle du papier crème.** Le fond reste crème (teinte 85) ; on alterne crème, crème 2 et bande charbon d'une section à l'autre. Un blanc pur ou un fond bleuté sort du système.

## Typography

**Display et titres :** Hedvig Letters Serif (secours : Georgia, serif), un seul poids (400), interlettrage légèrement resserré. **Nom dans l'en-tête :** Cormorant Garamond 600 (3,5rem ordinateur, 2,25rem mobile) avec « Architecte DE, HMONP, 27 ans » dessous. **Texte et étiquettes :** Geist (secours : system-ui), 400 et 500.

### Hierarchy
- **Display** (400, 3,75rem, interligne 1,02, -0,022em) : le titre de page.
- **Headline** (400, jusqu'à 3,5rem, interligne 1,05) : les titres de section.
- **Title** (400, 1,625rem, interligne 1,2) : titres de projet et de ligne.
- **Body** (400, 1rem, interligne 1,55, 65ch maximum) : texte courant.
- **Label** (500, 0,875rem, casse normale, sans espacement) : légendes, liens de navigation, pied de page.

### Named Rules
**La règle des étiquettes ordinaires.** Aucune capitale espacée, aucun petit capitale : les étiquettes sont dans la police de texte, une taille en dessous, en casse normale.

## Layout

Conteneur centré de 1440px au maximum, gouttières de 64px (24px sous 60rem, 16px sous 40rem), douze colonnes espacées de 32px. Les sections sont séparées de 120 à 144px, la grille d'espacement est 8, 12, 16, 24, 40, 64, 96 et 144px. La page d'accueil s'ouvre sur une photo pleine largeur qui remplit l'écran, le titre posé à sa base. Les travaux suivent une grille de deux rangées en largeurs 7/5 puis 5/7, avec une hauteur de photo commune. Sous 60rem, tout passe sur une colonne.

## Elevation & Depth

Plat. Aucune ombre sur les cartes ni les boutons : la profondeur vient des filets, du contraste de papier et d'un bandeau d'encre. Seul un objet de papier (une feuille, une carte) peut porter une ombre portée décalée vers le bas à droite, avec un décalage et un flou ; elle n'est pas utilisée dans la maquette actuelle.

## Shapes

Rayon de 3px partout (photos, boutons, champs). Bordures d'un pixel. Les photographies portent un fin contour intérieur d'encre à 8 % et huit repères de coupe de 10px, décalés de 12px hors de leurs angles.

## Components

### Buttons
Rectangles de 48px de haut, rayon 3px, texte Geist 500. Le bouton principal est rempli d'orange avec texte d'encre ; le bouton calme a un contour d'encre, fond transparent ; sur le bandeau sombre, le contour et le texte passent au papier. Survol : fond légèrement teinté. Actif : décalage de 1px vers le bas. Focus : anneau de 2px, immédiat.

### Navigation
Une ligne : le nom en serif à gauche, trois liens à droite (Travaux, À propos, Contact), sans bouton. Le lien survolé reçoit un soulignement orange.

### Project cards
Une photo à rayon 3px entre repères de coupe, puis le titre en serif et une ligne de type de projet en gris. Au survol, seul le titre se souligne en orange ; la photo ne bouge pas.

### Index rows
Lignes de 72 à 120px séparées par des filets, titre à gauche, une phrase à droite ; un filet d'encre ouvre la série.

### Contact band
Bandeau d'encre pleine largeur, titre en papier, adresse en emplacement à remplir (bordure en tirets), bouton calme.

## Do's and Don'ts

### Do:
- **Do** garder les valeurs dans `maquette/tokens.css` et n'écrire aucune couleur ni police en dur ailleurs.
- **Do** mettre les photographies d'abord, grandes (au moins 6 colonnes sur 12 ou pleine largeur), en couleurs vraies.
- **Do** réserver l'orange au bouton principal et au soulignement des liens survolés.
- **Do** laisser un fait inconnu en emplacement à bordure en tirets plutôt que d'inventer.
- **Do** créditer toute photographie de bibliothèque en pied de page.

### Don't:
- **Don't** employer de capitales espacées, de surtitres au-dessus des titres, ni de textes joints par des points médians.
- **Don't** mettre du noir ou du blanc purs, ni un papier crème.
- **Don't** utiliser de dégradés, de verre flou, d'ombres sur les cartes, ni de cartes dans des cartes.
- **Don't** faire zoomer ou tourner une photo au survol.
- **Don't** présenter les photographies de l'agence ou de la bibliothèque comme des projets de l'architecte.

## Pages et comportements (2026-12-20)

Pages maquettées dans `maquette/` : `index.html`, `travaux.html`, `a-propos.html`, `contact.html` (responsives). Référence visuelle complète, vues ordinateur et mobile : l'artefact de design cité dans `CLAUDE.md`.

- **En-tête** identique partout : nom Lara PERRAUD (Cormorant Garamond), métier et âge dessous, menu Travaux, À propos, Contact.
- **Pied de page** identique partout : nom, métier, adresse et e-mail à confirmer, icônes Instagram et LinkedIn, liens, crédits photo.
- **Projets** : photo seule au repos ; au survol, cadre crème translucide presque de la taille de l'image avec « [Ville], [Pays] » en grand, le nom, le type, l'année de production et d'achèvement. Sur écran tactile (sans survol), les informations passent sous la photo. Écart connu avec l'artefact : sur mobile, l'artefact montre une liste numérotée avec vignettes et ligne active, la maquette HTML empile des cartes.
- **Page Travaux** : photos en grand sur deux colonnes (une sur mobile), sous-titre simple, zoom de 5 % sur 1,8 s au survol.
- **À propos** : préface à la première personne avec portrait, parcours (formation, expériences) sur crème 2, maîtres d'ouvrage sur bande charbon.
- **Contact** : nom, prénom, e-mail, téléphone facultatif, type de projet, message (grand champ), sur une bande crème 2. Envoi à brancher côté Hugo.
