# ADR-002 : Monorepo

- **statut** : accepté

## Contexte
Plusieurs services, une CI commune, une équipe réduite

## Décision
Un seul dépôt git (`services/`, `infra/`, `docs/`)

## Conséquences
- Changements transverses (contrats, infra) dans une seule PR
- CI à filtrer par chemin pour ne builder que les services modifiés