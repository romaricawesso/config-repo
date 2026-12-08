# config-repo

Dossier de configuration du projet **school-spring-cloud**, versionné avec le reste du projet sur GitHub.

Le **configserver** (Spring Cloud Config, port 8888) lit ces fichiers et les fournit aux microservices au démarrage.

## Fichiers

| Fichier | Contenu |
|---|---|
| `departement-service.yaml` | valeurs communes de departement-service (tous profils) |
| `departement-service-qa.yaml` | departement-service, profil `qa` |
| `departement-service-prod.yaml` | departement-service, profil `prod` |
| `teacher-service.yaml` | valeurs communes de teacher-service (tous profils) |
| `teacher-service-qa.yaml` | teacher-service, profil `qa` |
| `teacher-service-prod.yaml` | teacher-service, profil `prod` |

Convention de nommage : `<spring.application.name>-<profil>.yaml`.
Le fichier sans profil est toujours chargé ; le fichier du profil actif complète et remplace ses valeurs.

## Vérifier ce que reçoit un service

Avec le configserver lancé :

- http://localhost:8888/departement-service/default
- http://localhost:8888/departement-service/qa
- http://localhost:8888/teacher-service/prod

## Modifier une valeur

1. Modifier le fichier YAML, puis `git commit` et `git push`.
2. Le configserver relit le dépôt à la requête suivante.
3. Redémarrer le service concerné pour qu'il prenne la nouvelle valeur.

> Ne jamais mettre de mot de passe ni de secret en clair dans ce dépôt.
