# Architecture générale

## Un monolithe modulaire

L’interface Angular parle à une API Django REST. Côté Django, les domaines restent distincts : parcours, sessions, émargement, évaluations, feedback, organisations, projets et portfolios. PostgreSQL est la référence pour les données métier.

**Pourquoi ce choix ?** Une décision comme publier une version de parcours ou transférer la responsabilité d’une session touche plusieurs objets qui doivent rester cohérents. Une base transactionnelle commune permet de traiter ces changements sans faire transiter l’état entre plusieurs services.

**Le compromis.** Un seul backend ne garantit pas des frontières propres. Il faut nommer les responsabilités, garder des règles d’accès propres aux domaines et éviter de créer une abstraction commune quand deux fonctions se ressemblent mais n’ont pas le même sens. Une séparation en services ne se justifierait que pour résoudre un problème mesuré.

## Séparer les processus sans découper le produit

Dans la topologie de référence, un point d’entrée sert l’interface et transmet les requêtes à l’application web. Les traitements de feedback, d’émargement et de maintenance tournent dans des processus distincts issus du même backend. Ils peuvent être redémarrés séparément ; l’interruption d’un traitement doit être observable sans être confondue avec l’arrêt de toute l’application.

PostgreSQL reste l’autorité transactionnelle. Redis soutient certains échanges et mécanismes d’exploitation ; il ne remplace pas la base métier. Les migrations et sauvegardes sont des opérations explicites, distinctes du trafic courant.

Cette topologie a été vérifiée dans un environnement isolé. Elle ne constitue ni une promesse de capacité ni une description d’un déploiement public.
