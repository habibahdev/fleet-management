# Contracts d'API

| Fichier | Service | Port |
|---|---|---|
| `vehicle-service.openapi.yaml` | Véhicules | 8081 |
| `driver-service.openapi.yaml` | Conducteurs | 8082 |
| `maintenance-service.openapi.yaml` | Maitenance | 8083 |
| `location-service.openapi.yaml` + `location.proto` | Localisation (REST + gRPC) | 8084 |
| `event-service.openapi.yaml` | Événements | 8085 |
| `gateway.schema.grapqls` | API gateway GraphQL | 8080 |

## Conventions

- préfixe `/api/v1`, JSON, dates ISO-8601 UTC, identifiants UUID
- pagination `page` / `size` / `sort` ; réponse `{content, page, size, totalElements, totalPages}`
- erreurs au format RFC 7807 (`application/problem+json`)
- codes : 400 validation, 401 jwt, 403 rôle, 404 introuvable, 409 conflit d'état, 422 règle métier
- chaque opération déclare ses rôles dans `x-required-roles`

## Matrice des rôles

| Action | admin | manager | technicien | utilisateur |
|---|:-:|:-:|:-:|:-:|
| lecture (véhicule, positions, interventions, alertes) |&#x2714;|&#x2714;|&#x2714;|&#x2714;|
| lecture conducteurs |&#x2714;|&#x2714;|&#x2714;| - |
| créer / modifier véhicules, conducteurs, assignations, plans, zones | &#x2714; | &#x2714; | -|-|
| changer le statut d'un véhicule |&#x2714;|&#x2714;|&#x2714; |-|
| démarrer /terminer une intervention, traiter une alert |&#x2714;|&#x2714;|&#x2714;|-|
| supprimer (véhicule, conducteur, plan, zone|&#x2714;|-|-|-|

Le minimum exigé par le sujet est 2 rôles (admin, utilisateur) ; les 4 rôles sont prévus

## Outils

- visualiser : swagger ui
- génération de code : côté spring, springdoc exposera le contrat réel pour comparaison
