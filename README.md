# Refuge LMS

**Français** · [English](README.en.md)

Refuge LMS est une plateforme qui relie formation, progression et portfolio. On peut y monter un parcours personnel, suivre une formation en groupe, organiser des sessions pour un organisme et choisir quelles réalisations montrer à l’extérieur.

Ce dépôt présente l'application en images ; son code source reste privé.

[Suivre un cas de formation](https://github.com/john7440/refuge-lms-showcase/wiki/Lancer-une-formation) · [Voir la galerie](docs/Galerie.md) · [Ouvrir le wiki GitHub](https://github.com/john7440/refuge-lms-showcase/wiki)

![Accueil de Refuge LMS et navigation publique](captures/01-accueil.png)

## Quatre usages

| Espace | Ce qu’on peut y faire |
| --- | --- |
| **Apprendre** | Organiser des parcours personnels, suivre ses objectifs et ses compétences, retrouver les activités d’une session et ses travaux. |
| **Enseigner** | Concevoir des parcours versionnés, animer des sessions et planifier les activités. Suivre l’émargement, les évaluations, les retours et les livrets de suivi. |
| **Organiser** | Gérer les membres et les équipes d’un organisme, déléguer des responsabilités sur les sessions et suivre leur activité depuis un espace dédié. |
| **Partager** | Documenter ses projets, les relier à des compétences, publier une sélection dans un portfolio ou explorer les réalisations publiques. |

## Du parcours à la réalisation

L’espace personnel permet de préparer plusieurs parcours et de savoir où on en est sans attendre d’être inscrit à une formation.

![Trois parcours personnels illustrés et leur état d’avancement](captures/03-parcours.png)

Quand une réalisation est prête à être montrée, elle peut rejoindre un portfolio. Les projets qu’on ne souhaite pas publier restent à part.

![En-tête du portfolio de démonstration avec un projet mis à la une](captures/04-portfolio.png)

[Voir les projets et les compétences du portfolio](docs/Galerie.md#voir-les-projets-et-les-comp%C3%A9tences-du-portfolio)

[Voir les autres écrans : tableau de bord, calendrier, organisation et exploration des projets](docs/Galerie.md)

## Sous le capot

L’interface est en Angular et TypeScript. Le backend utilise Django et Django REST Framework, avec PostgreSQL. L’architecture reste celle d’un monolithe modulaire ; l’application web et les traitements de fond peuvent tourner dans des processus distincts.

[Lire le wiki d’architecture](https://github.com/john7440/refuge-lms-showcase/wiki) : parcours et sessions versionnés, permissions, publication et stratégie de validation.

Les captures montrent l’interface réelle avec des données de démonstration. Elles ne donnent pas accès à une instance publique ni au code source.
