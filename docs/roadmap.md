# Roadmap — API bancaire CQRS / Event Sourcing / Axon

> Portfolio senior · `dev-babacar` · Semaines 1 et 2 terminées, couche application ajoutée

**Stack** : Java 21 · Spring Boot 4.1.1 · Axon Framework 4.13.0 · PostgreSQL 16 · Keycloak · Docker Compose · GitHub Actions · JaCoCo
**Prévu** : Testcontainers (semaine 3) · SonarCloud (semaine 7)

## Avancement

| Semaine | Contenu | Statut |
|---|---|---|
| 1 | Fondations, premier agrégat (ouverture de compte), CI | ✅ |
| 2 | Dépôt, retrait, règle de solde, replay | ✅ |
| 2 bis | Couche application (ports d'entrée, service), règles ArchUnit | ✅ |
| 3 | Côté lecture : projection du solde, tests Testcontainers | 🔜 |
| 4 | Historique des transactions, solde à une date précise | |
| 5 | Virement : Saga, cas nominal | |
| 6 | Virement : échecs et compensation | |
| 7 | API REST, Keycloak (resource server), SonarCloud | |
| 8 | README, ADR, collection Postman, finitions | |
| 9 | Production readiness (voir la checklist plus bas) | |

## Architecture

Hexagonale, avec CQRS et Event Sourcing. Monolithe modulaire : un seul Spring Boot, bus de commandes local (Axon Server désactivé).

```
com.dev.babacar.banking
├── domain
│   ├── account            BankAccount (agrégat), Money, exception/
│   ├── command            OpenAccount, DepositMoney, WithdrawMoney
│   └── event              AccountOpened, MoneyDeposited, MoneyWithdrawn
├── application
│   ├── port/in            OpenAccountUseCase, DepositMoneyUseCase, WithdrawMoneyUseCase
│   ├── port/out           (semaine 3) port de lecture des projections
│   └── service            AccountApplicationService
├── adapter
│   ├── in/web             (semaine 7) contrôleur REST
│   ├── in/event           (semaine 3) handlers de projection
│   └── out/persistence    (semaine 3) implémentation JPA du port de lecture
└── config                 (semaines 3 et 7) Axon, sécurité
```

### Règles de dépendance (vérifiées par ArchUnit)
- `domain` ne dépend ni de `application`, ni de `adapter`, ni de `config`.
- `domain` ne dépend ni de Spring Web, ni de Spring Data, ni de JPA.
- `application` ne dépend pas de `adapter`.

**Compromis assumé** : les annotations de modélisation d'Axon (`@Aggregate`, `@CommandHandler`, `@EventSourcingHandler`) sont autorisées dans le domaine. Les écarter obligerait à dupliquer l'agrégat.

## Décisions actées

| Sujet | Décision |
|---|---|
| Versions | Spring Boot 4.1.1 et Axon 4.13.0 (le support de Spring Boot 4 est arrivé avec Axon 4.13.0 ; Spring Boot 3.5 est en fin de vie) |
| Authentification | Keycloak, IdP externe. L'application ne fait que de l'autorisation (JWT) |
| Base de données | Une instance PostgreSQL, deux bases : `banking_db` et `keycloak_db`. Port hôte 5434 en local |
| Event Store | PostgreSQL via JPA/JDBC, pas d'Axon Server |
| Schéma Axon | `ddl-auto: update` pour l'instant ; à remplacer par des scripts Flyway (ADR-005) |
| Horodatage | Pas de champ `Instant` dans les événements : Axon enregistre déjà l'horodatage |
| Montants | `Money` toujours normalisé à 2 décimales |

## Workflow Git

- Branche d'intégration : `develop`. Branches de travail : `feat/...`, `fix/...`, `docs/...`, créées depuis `develop`.
- Une PR par branche vers `develop`, CI verte obligatoire avant le merge.
- Un commit par fonctionnalité, messages conventionnels (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `ci:`).
- `develop` est livré dans `main` à la fin d'un bloc cohérent, avec **« Create a merge commit »** (jamais « Squash »), puis un tag `vX.Y.Z`.

## ADR

| # | Sujet | Statut |
|---|---|---|
| 001 | Axon Framework contre une implémentation manuelle ; compromis des annotations dans le domaine ; monolithe modulaire | À rédiger |
| 002 | Event Store : PostgreSQL via JPA contre Axon Server | À rédiger |
| 003 | Solde à une date précise : rejeu contre projection enrichie | À rédiger |
| 004 | Virement : Saga (orchestration) et compensation | À rédiger |
| 005 | Schémas séparés : tables Axon (Hibernate puis Flyway) contre projections (Flyway) | À rédiger |
| 006 | Keycloak (IdP externe) et PostgreSQL à instance unique | À rédiger |

## Checklist « production readiness » (semaine 9)

- [ ] Secrets hors du dépôt (variables d'environnement, profils `dev` et `prod`)
- [ ] Tables Axon sous Flyway, puis `ddl-auto: validate`
- [ ] Keycloak en mode production (HTTPS, nom d'hôte, realm exporté en JSON)
- [ ] Sérialisation des événements tranchée (XStream par défaut, ou Jackson)
- [ ] Stratégie de versionnage des événements (upcasters)
- [ ] Gestion des conflits de concurrence et idempotence des commandes
- [ ] `GlobalExceptionHandler` : 400, 404, 422 (solde insuffisant)
- [ ] Observabilité : Actuator, logs structurés
- [ ] Sauvegardes PostgreSQL (l'Event Store est la seule vérité)
- [ ] Mises à jour de dépendances suivies (Dependabot)
- [ ] `Dockerfile` de l'application et compose de production avec healthchecks
