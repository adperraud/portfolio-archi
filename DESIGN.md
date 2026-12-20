---
name: Portfolio d'architecte
description: Une planche d'épreuve claire où les photographies de bâtiments passent avant tout le reste.
colors:
  paper: "oklch(97.2% 0.006 215)"
  paper-2: "oklch(94% 0.009 215)"
  paper-3: "oklch(90.5% 0.011 215)"
  ink: "oklch(16% 0.032 250)"
  ink-2: "oklch(34% 0.022 245)"
  muted: "oklch(49% 0.018 240)"
  rule: "oklch(84% 0.010 225)"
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
    backgroundColor: "{colors.orange-construction}"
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

Le site se lit comme la planche d'épreuve d'un atelier : un papier blanc légèrement bleuté, une encre bleu-noir, des photographies en couleurs vraies, tenues entre des repères de coupe comme avant impression. Une seule couleur chaude, un orange de chantier, marque l'unique action principale. Le reste est de la typographie et des filets.

Le ton est calme et exact. Le texte est court et factuel ; les photographies portent le propos. Les repères de coupe et la trame de points rappellent le dessin d'architecte sans le singer : ils restent discrets et n'apparaissent que sur les photographies et en haut de page. Sont écartés : les effets de démonstration, les cartes ombrées, les dégradés, tout ce qui passerait avant le bâtiment.

**Key Characteristics:**
- Papier froid, jamais crème ; encre bleu-noir, jamais noir pur.
- Une serif contemporaine pour les titres, une sans-serif neutre pour tout le reste.
- Photographies grandes, de niveau, en couleurs vraies, sans filtre.
- Un seul orange, réservé à l'action principale et au tracé de construction.
- Presque aucun mot de décoration : étiquettes en casse normale, sans capitales espacées.

## Colors

Une palette froide de papiers et d'encres, avec un seul accent chaud.

### Primary
- **Orange de chantier** (oklch(68% 0.172 50)) : fond du bouton principal et soulignement des liens au survol. Jamais en aplat de section, jamais en texte.

### Neutral
- **Papier d'atelier** (oklch(97.2% 0.006 215)) : fond de page.
- **Papier d'atelier, ton 2 et 3** (oklch(94% 0.009 215), oklch(90.5% 0.011 215)) : bandeaux de section et fond de chargement des photos.
- **Encre bleu-nuit** (oklch(16% 0.032 250)) : titres, texte principal, bandeau de contact.
- **Encre, ton 2** (oklch(34% 0.022 245)) : texte courant secondaire.
- **Gris d'étiquette** (oklch(49% 0.018 240)) : légendes et métadonnées.
- **Filet** (oklch(84% 0.010 225)) : séparateurs d'une ligne.
- **Anneau de focus** (oklch(52% 0.15 48)) : contour de focus clavier, visible immédiatement.

### Named Rules
**La règle de l'orange unique.** L'orange remplit le seul bouton principal d'une page et ne sert nulle part ailleurs en aplat.

**La règle du papier froid.** Le fond reste bleuté (teinte 215). Un papier chaud ou crème sort du système.

## Typography

**Display et titres :** Hedvig Letters Serif (secours : Georgia, serif), un seul poids (400), interlettrage légèrement resserré. **Texte et étiquettes :** Geist (secours : system-ui), 400 et 500.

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
