# ADR-006 : Transactional outbox et consommateurs idempotents

- **statut** : accepté

## Contexte
Écrire en base puis publier sur Kafka n'est pas automatique : un crash entre les deux perd ou duplique un événement

## Décision

- les services producteurs écrivent l'événement dans `outbox_events` dans la même transaction que la donnée métier ; un relais (scheduler spring) publie ensuite sur Kafka et renseigne `published_at`
- les consommateurs enregistrent chaque `event_id` traité dans `processed_events`pour ignorer les doublons

## Conséquences
- Livraison sans perte, effets idempotents
- Une table et un job de relais supplémentaires par service producteur