# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Site statique Hugo, avec le thème Ananke importé comme module Hugo (`hugo.toml`, `go.mod`). Le thème doit rester interchangeable : la sœur d'Adrien pourra fournir plus tard sa propre identité visuelle. La maquette HTML/CSS (`maquette/`) sert de base aux templates Hugo à venir. Adrien édite le contenu lui-même en V1, de préférence via une interface graphique plutôt que la ligne de commande Git.

## Users

Visiteurs : futurs clients (maîtres d'ouvrage publics, entreprises, particuliers) et employeurs ou confrères d'une jeune architecte DE, HMONP. Ils arrivent pour juger rapidement la qualité de ses réalisations, puis la contacter. [Inféré à partir du brief, à confirmer par Adrien : les profils de visiteurs exacts n'ont pas été précisés.]

Éditeur du site : Adrien, qui gère le contenu seul, écrit en français et préfère les outils graphiques.

## Product Purpose

Un portfolio en ligne pour la sœur d'Adrien, architecte. Il montre ses projets de façon rapide et condensée, permet d'ouvrir une page détaillée par projet (textes explicatifs, photos, plans), présente son parcours et offre un moyen de contact. Le succès : un visiteur comprend en quelques secondes le type de projets qu'elle réalise, et lui écrit.

## Positioning

Une pratique centrée sur la réhabilitation patrimoniale et les matériaux biosourcés (bois, pierre, métal), appliquée à des programmes variés : équipements publics et tertiaires, logements collectifs et individuels. Le site met les photographies en premier et les textes ensuite, sans effet de démonstration.

## Operating Context

- Parcours : diplômée d'État d'architecte, habilitation HMONP, architecte depuis 2023 à l'Atelier du Trait.
- Projets cités par Adrien (de mémoire, à confirmer) : réhabilitation d'un couvent, logements dans un ancien commissariat.
- Pages voulues : Works (grille condensée de tous les projets, accès à la page détail par survol ou clic), page détail par projet, À propos (parcours), Contact (formulaire avec les champs essentiels : nom, e-mail, message, éventuellement téléphone ou type de projet).
- Contenu en français.

## Capabilities and Constraints

- Site 100 % statique : un formulaire de contact exige un service externe ou un point d'envoi à brancher plus tard ; ce choix est encore ouvert.
- Thème interchangeable : les choix visuels vivent dans des variables (`maquette/tokens.css`), pas dans le balisage.
- Pas de nom, d'adresse e-mail ni de photographies de ses projets pour l'instant. Les noms de projets et les années sont à confirmer.
- Pas d'outillage Node/npm ni de CI sur le dépôt Hugo, hors outils de design de la maquette.

## Brand Commitments

Aucune identité visuelle n'existe pour l'instant. Ton demandé par Adrien : simple, élégant, classe, sans fioritures, avec des photos visibles tout de suite qui mettent en contexte les réalisations, sans trop détailler.

## Evidence on Hand

- Trois photographies de projets de l'agence Atelier du Trait, fournies par Adrien comme références visuelles seulement (équipement public avec jardin, salle festive en bois, bâtiment de pierre à façade vitrée). Ce ne sont pas des projets de sa sœur : ne pas les présenter comme tels.
- La maquette utilise des photos de substitution de Wikimedia Commons, créditées en pied de page, à remplacer par ses vraies photos.
- Absent, à ne pas inventer : nom, adresse e-mail, téléphone, témoignages, chiffres, liste définitive des projets.

## Product Principles

1. Les photographies passent avant le texte ; le texte explique sans submerger.
2. Rien d'inventé : un fait inconnu reste un emplacement à remplir, jamais une valeur plausible.
3. Le contenu s'édite sans toucher au code, et le thème se remplace sans réécrire les pages.
4. Simple et clair : peu de sections, peu de mots par écran, une action par page.
5. Le contact reste à un clic de chaque page.

## Identité confirmée (2026-12-20)

Elle s'appelle Lara PERRAUD, 27 ans, architecte DE, HMONP, à l'Atelier du Trait depuis 2023. Les textes de présentation sont à la première personne. Restent à fournir par Adrien : adresse, e-mail, téléphone d'affichage, réseaux, écoles et années, anciens employeurs, maîtres d'ouvrage, lieux et années des projets, vraies photos (dont le couvent).
