# ADR-004 : Keycloak pour l'authentification et l'autorisation

- **statut** : accepté

## Décision
Realm `fleet`, OIDC/OAuth2. Les services sont des *resource servers* qui valident les JWT ; aucun mot de passe géré hors Keycloak. Rôle : `admin`, `manager`, `technicien`, `utilisateur`

## Conséquences
- Configuration du realm exportée en JSON et importée automatiquement

## Détail d'implémentation
- Clients : `fleet-frontend` (public, Authorization), `fleet-simulator` (client credentials), `fleet-api-test` (dev uniquement)
- Les services et la gateway ne sont pas des clients Keycloak : ils valident émetteur, signature (jwks) et audience `fleet-api`
- Aucun secret dans le dépôt : placeholders dans `realm-fleet.json`, valeurs injectées à l'import (Kubernetes Secrets en déploiement)
- Voir `docs/keycloak.md`