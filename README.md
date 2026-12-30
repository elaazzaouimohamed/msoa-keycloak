# Keycloak MSOA

Ce dépôt contient la configuration Keycloak du projet pour Kubernetes, le realm MSOA et le script d'import des secrets techniques. Le manifest utilise l'image officielle Keycloak 26.2.5.

Le déploiement utilise le namespace, la base PostgreSQL, les secrets et l'Ingress du [dépôt Infrastructure](https://github.com/elaazzaouimohamed/msoa-infrastructure). Ce dépôt fournit les fichiers de configuration du service.
