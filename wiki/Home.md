# Pourquoi Refuge LMS est construit comme ça

> **Archive.** Ce dossier conserve la première version de la documentation. Pour les pages à jour et les exemples illustrés, ouvrez le [wiki GitHub de Refuge LMS](https://github.com/john7440/refuge-lms-showcase/wiki).

Refuge LMS réunit deux usages qui se croisent : apprendre et montrer ce qu’on sait faire, d’un côté ; organiser des formations et suivre leur déroulement, de l’autre. Ce wiki explique les décisions qui permettent de faire cohabiter ces usages.

- [Architecture générale](Architecture-generale.md) : pourquoi garder un seul backend métier et séparer certains processus en exploitation.
- [Parcours et sessions](Parcours-et-sessions.md) : comment faire évoluer un parcours sans réécrire ce qu’une promotion a suivi.
- [Permissions et publication](Permissions-et-publication.md) : qui peut agir sur une session, lire un projet ou voir un portfolio.
- [Tests et exploitation](Tests-et-exploitation.md) : comment vérifier les comportements métier, l’interface et la reprise en cas de panne.

Les exemples utilisent des données fictives. Ces pages présentent les décisions et leurs compromis sans exposer le code privé ni les paramètres d’exploitation.
