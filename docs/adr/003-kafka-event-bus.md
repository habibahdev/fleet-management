# ADR-003 : Kafka comme bus d'événements

- **statut** : accepté

## Contexte
Communication asynchrone inter-services et saga pattern demandés

## Décision
Un topic par domaine (`vehicle.events`, `driver.events`, `maintenance.events`, `location.events`, `alerts`) et un topic `.DLT` associé, message JSON avec enveloppe commune, clé choisie pour préserver l'ordre là où il compte (détail eet catalogue dans `docs/events.md`). Sagas en chorégraphie, sans orchestrateur. Les positions GPS passent en gRPC, pas par Kafka

## Conséquences
- Ordre garanti par agrégat (même clé = même partition)
- Consommateur idempotents requis
- JSON retenu pour la simplification