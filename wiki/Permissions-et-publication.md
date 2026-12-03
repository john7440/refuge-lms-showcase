# Permissions, organisations et publication

## Le rôle ne suffit pas

Une personne peut faire partie d’un organisme, intervenir sur une session précise et posséder en parallèle des projets personnels. Les permissions combinent le rôle, la ressource et le contexte : appartenance à une organisation, affectation à une session ou partage d’un projet. L’API vérifie les droits ; l’interface s’en sert pour afficher les actions disponibles.

## La formation appartient à l’organisme

Pour une session institutionnelle, changer de responsable ne change pas le propriétaire de la formation. L’organisme garde le parcours publié et l’historique de la session. Un mandat peut être réattribué, sans donner à tous les membres les mêmes droits sur les données des apprenants.

Les projets et portfolios personnels gardent leur propre logique. Donner accès à un projet privé à quelqu’un ne le publie pas. Un portfolio est privé par défaut et sa publication relève d’une action explicite.

## Le compromis

Cette séparation coûte plus cher à spécifier et à tester qu’un simple « admin ou utilisateur ». Elle évite qu’un pouvoir de coordination devienne automatiquement un droit de voir les travaux ou réponses de toute une promotion. Parmi les cas de régression à couvrir : un membre quitte une organisation, un mandat change, ou un portfolio repasse en privé.
