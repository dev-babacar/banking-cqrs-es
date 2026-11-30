---
tags: [projet-03, index]
aliases: [Index, Sommaire projet 03]
---

# Projet 03 — API bancaire CQRS / Event Sourcing / Axon

> Stack : Java 21 · Spring Boot 4.1.1 · Axon Framework 4.13.0 · PostgreSQL 16 · Keycloak · Docker · GitHub Actions

## Le flux à savoir dessiner de mémoire

```
Commande → CommandGateway → Agrégat (rejoue son historique, puis valide)
        → apply(Événement) → Event Store (persisté) → publié → Projection (lecture)
```

## Semaine 1 — Fondations
- [[Event Sourcing]]
- [[CQRS]]
- [[Aggregate]]
- [[CommandHandler vs EventSourcingHandler]]
- [[Commande vs Evenement]]
- [[AggregateTestFixture]]

## Semaine 2 — Dépôt et retrait
- [[Replay]]
- [[Money - Value Object]]
- [[Event Store vs Projection]]

## À venir
- Semaine 3 : projections (côté lecture) et tests d'intégration Testcontainers
- Semaine 4 : historique des transactions et solde à une date précise
- Semaines 5-6 : virement et Saga avec compensation

## Les 3 phrases à retenir
1. `@CommandHandler` **valide**, il ne modifie jamais l'état.
2. `@EventSourcingHandler` **modifie l'état**, il ne valide jamais rien.
3. L'état d'un agrégat est **toujours** le résultat du rejeu de ses événements.
