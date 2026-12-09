# CVif : architecture, CI/CD et exploitation d'un SaaS en production

Architecture, chaîne GitLab CI/CD, observabilité et sécurité de CVif, SaaS français d'aide à la rédaction de CV et de lettres de motivation par IA, exploité en trois environnements auto-hébergés.

![Étude de cas](https://img.shields.io/badge/type-étude_de_cas-334155)
![Next.js](https://img.shields.io/badge/Next.js-16-111827)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-336791)
![GitLab CI](https://img.shields.io/badge/CI%2FCD-GitLab-FC6D26)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)

![Architecture d'un environnement](docs/diagrams/architecture.svg)

> **English summary.** Case study of the platform behind CVif, a French SaaS that helps users write CVs and cover letters with AI: self-hosted Docker Compose stacks behind Traefik, three environments fed by a GitLab CI/CD pipeline with security scans, rolling deployments, backup before migration and rollback, point-in-time recovery with wal-g plus encrypted off-site copies, a separate observability stack (Prometheus, Loki, Grafana, GlitchTip) and layered hardening (SOPS and age, read-only non-root containers, access lock at the proxy). Development is run by a supervised team of AI agents; the code is private.

## Vue d'ensemble

CVif lit le CV d'un candidat et une offre d'emploi, aide à adapter le CV, à écrire la lettre et exporte le tout en PDF lisible par les logiciels de recrutement (ATS). Équipe de trois personnes (un dirigeant, une responsable marketing, un CTO) ; rôle de CTO depuis septembre 2026.

Point de départ : reprise et industrialisation d'une base de code existante. Objectif : un service qui évolue chaque jour sans casser la production, avec des sauvegardes restaurables et des incidents détectés avant les utilisateurs.

## Points clés

- **Point d'entrée unique** : une pile Docker Compose par environnement derrière Traefik ; services internes (génération PDF, correcteur d'orthographe) sur des réseaux Docker sans accès à Internet.
- **Trois environnements** : dev (branche `dev`), staging (branche `main`), prod (étiquette de version puis job manuel). La production ne reçoit que ce que la préproduction a validé.
- **CI/CD GitLab** : contrôles, tests, scans de sécurité, construction d'image, déploiement en roulement avec sauvegarde avant migration et contrôle de santé, retour arrière par relance de la version précédente, vérifications de performance et de sécurité.
- **Sauvegarde et reprise** : archivage continu PostgreSQL (wal-g) pour la restauration à un instant donné, copie chiffrée hors site chaque nuit (restic), vidage quotidien de chaque base avec rétention 7 jours, 4 semaines, 6 mois ; restauration testée sur l'archive réelle.
- **Observabilité** : pile séparée surveillant les trois environnements, alertes sur les symptômes (service coupé, erreurs, latence, disque, sauvegarde ancienne, budget IA).
- **Sécurité** : conteneurs durcis, secrets d'infrastructure chiffrés, compte d'administration unique avec double authentification, verrou d'accès au proxy pendant les phases de test.
- **Passerelle IA** : un module unique pour tous les appels aux modèles, avec budgets, quotas par utilisateur et journal des coûts.

## Architecture

- **Point d'entrée** : Traefik termine le TLS (Let's Encrypt), pose les en-têtes de sécurité et les limites de débit. Rien d'autre n'est exposé.
- **Application et worker séparés** : l'application Next.js sert les pages et l'API ; un worker (pg-boss, même image) exécute les tâches longues hors des requêtes.
- **Deux instances Chromium isolées** : l'une fabrique les PDF et les aperçus, sur un réseau sans Internet, à partir de pages protégées par un jeton signé à durée courte ; l'autre, sur son propre réseau, lit les offres d'emploi en ligne. Les deux rôles ne partagent rien.
- **Données** : PostgreSQL 17 (Prisma) avec des rôles séparés par usage ; fichiers dans MinIO (API S3).
- **IA** : Claude pour la lecture et la rédaction ; Gemini en repli uniquement sur des données publiques (offres d'emploi), jamais sur un CV.

### Chaîne CI/CD

![Chaîne CI/CD](docs/diagrams/chaine-ci-cd.svg)

| Étape | Contenu |
|---|---|
| Contrôles | validation du schéma Prisma, ESLint, Prettier, vérification de types, cohérence du code partagé avec l'interface d'administration |
| Sécurité | recherche de secrets (gitleaks), audit des dépendances (npm audit), scan d'image (Trivy) |
| Tests | unitaires et d'intégration, sur PostgreSQL et MinIO jetables |
| Image | construction de l'image Docker, envoi des source maps au suivi d'erreurs |
| Déploiement | sauvegarde de la base, migrations, remplacement des conteneurs en roulement, contrôle de santé |
| Vérifications | tests de fumée, Lighthouse (budgets de performance), OWASP ZAP, parcours de bout en bout chaque nuit |

Décisions d'exploitation :

- **Deux runners** : contrôles sur un runner sans Docker ; le runner de déploiement n'accepte que les références protégées (`main`, étiquettes). Une branche de travail ne peut rien déployer.
- **Pas de registre d'images** : image construite sur l'hôte qui la fait tourner, moins de composants à sécuriser pour une équipe de trois.
- **Dépendances** : mises à jour proposées chaque semaine par Renovate, en demandes de fusion qui passent par la même chaîne.
- **Retour arrière** : relance du job de déploiement de la version précédente ; sauvegarde d'avant migration disponible si le schéma a changé.

### Observabilité

![Observabilité](docs/diagrams/observabilite.svg)

Journaux de tous les conteneurs et journal d'accès du proxy collectés par Alloy et stockés dans Loki ; métriques relevées par Prometheus (hôte, conteneurs, base, sondes externes) ; erreurs serveur et navigateur dans GlitchTip, après filtrage des e-mails, jetons et paramètres d'URL. Alertes remontées et tracées dans l'interface d'administration.

### Sécurité

| Couche | Mesure |
|---|---|
| Proxy | TLS, en-têtes de sécurité, limites de débit ; verrou d'accès par liste blanche pendant les phases fermées, avec ouverture programmée à une heure donnée |
| Conteneurs | utilisateur non root, système de fichiers en lecture seule, toutes les capacités Linux retirées, images épinglées par empreinte |
| Réseau | réseaux Docker séparés ; génération PDF et correcteur sans accès à Internet |
| Base | un rôle PostgreSQL par usage (application, administration, supervision) |
| Administration | interface séparée, compte unique, double authentification TOTP, accès filtré par adresse |
| Secrets | secrets d'infrastructure chiffrés dans le dépôt avec SOPS et age, jamais en clair ; gitleaks à chaque pipeline |
| Infrastructure as code | Ansible pour la configuration ; modules OpenTofu écrits et validés pour un futur hébergement cloud, pas encore appliqués |

### Développement par agents IA

Une grande partie du développement est confiée à des agents IA supervisés :

- **Un manager, des agents parallèles** : chaque agent travaille dans son propre worktree Git sur un périmètre écrit ; nombre d'agents simultanés borné par la machine et par les limites d'usage.
- **Fusion, push et déploiement réservés au manager** : les agents ne lancent aucune pipeline.
- **Relecture indépendante** : chaque lot est vérifié par un relecteur qui n'a pas écrit le code ; une fonction n'est terminée que si elle marche de bout en bout et se voit sur l'environnement de dev.
- **Modèle adapté à la tâche** : modèle de raisonnement pour la conception et les zones sensibles, modèle plus rapide pour les audits et les contrôles en masse.
- **Traçabilité écrite** : spécification, tickets, tests et état du lot, pour qu'une session reprenne le travail d'une autre.

## Stack

| Domaine | Outils |
|---|---|
| Application | Next.js 16, TypeScript, Prisma 5, pg-boss |
| Données | PostgreSQL 17, MinIO |
| Services internes | Playwright et Chromium (génération PDF, lecture d'offres), LanguageTool |
| IA | API Claude, API Gemini (repli sur données publiques) |
| Exposition | Traefik 3, Let's Encrypt |
| CI/CD | GitLab CE auto-hébergé, GitLab CI, Renovate, gitleaks, npm audit, Trivy, Lighthouse CI, OWASP ZAP |
| Sauvegarde | wal-g, restic, rclone, vidages PostgreSQL planifiés |
| Observabilité | Prometheus, Alertmanager, Loki, Grafana Alloy, Grafana, GlitchTip |
| Infrastructure | Docker Compose, Ansible, SOPS + age, OpenTofu (validé, non appliqué) |

## Structure du dépôt

```
.
├── README.md
└── docs/
    └── diagrams/     sources Graphviz (.dot) et SVG
        ├── architecture
        ├── chaine-ci-cd
        └── observabilite
```

Régénération des schémas :

```bash
for f in docs/diagrams/*.dot; do dot -Tsvg "$f" -o "${f%.dot}.svg"; done
```

## Résultats

Mesures relevées sur les environnements réels :

| Mesure | Résultat |
|---|---|
| Déploiement en roulement sous trafic | 77 s, 0 erreur sur 3 212 réponses pendant la bascule |
| Retour arrière vers la version précédente | 64 s |
| Restauration de la base à un instant donné (wal-g), sur l'archive réelle | 38 s |
| Délai entre l'arrêt volontaire de l'application et la réception de l'alerte « service coupé » | 3 min 11 s |

Le premier essai de déploiement sous charge a renvoyé 11 erreurs 502 pendant la bascule ; corrigé par une reprise automatique des requêtes (middleware de nouvelle tentative) au niveau du proxy.

## État du projet

- Service en production ; code privé, non publié dans ce dépôt.
- Modules OpenTofu écrits et validés, non appliqués.

## Mon rôle

- CTO depuis septembre 2026, dans une équipe de trois.
- Reprise de la base existante et industrialisation : architecture d'exécution, CI/CD, sauvegarde, observabilité, sécurité.
- Pilotage de l'équipe d'agents IA de développement.

---

Tous droits réservés. Étude de cas publiée à titre de portfolio ; le code de CVif est privé et n'est pas diffusé.
