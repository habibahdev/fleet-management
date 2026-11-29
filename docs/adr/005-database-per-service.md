# ADR-005 : Une base de données par service

- **statut** : accepté

## Décision
Chaque service possède sa base (PostgreSQL, TimescaleDB pour la localisation) ; migrations Flyway versionnées dans le service. Pas de jointure ni de clé étrangère entre bases : les références croisées sont des UUID, cohérence par événements

## Conséquences
- Couplage faible, déploiement indépendant
- Cohérence éventuelle à gérer via saga/événements