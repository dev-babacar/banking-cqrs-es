---
tags: [projet-03, concept, semaine-2]
aliases: [Replay, Rejeu, Rejeu d'événements]
---

# Replay (rejeu des événements)

## En une phrase
Reconstruire l'état d'un agrégat en réappliquant ses événements, dans l'ordre, depuis le premier.

## Ce qu'Axon fait avant chaque commande sur un compte existant
1. Lit tous les événements du compte dans l'Event Store.
2. Crée une instance vierge via le **constructeur vide**.
3. Appelle chaque `@EventSourcingHandler`, un par un, dans l'ordre.
4. L'état est reconstruit : seulement alors, le `@CommandHandler` est appelé.

## Exemple
Historique : ouverture à 100, dépôt de 200, retrait de 250.
- Après l'ouverture : `balance = 100`
- Après le dépôt : `balance = 300`
- Après le retrait : `balance = 50`
- Retrait de 100 demandé → **refusé** (50 < 100)

## Dans les tests
`fixture.given(événements...)` **décrit l'historique à rejouer**. C'est pour ça que `given` prend des événements, pas des commandes. Voir [[AggregateTestFixture]].

## Aussi vrai pour les projections
Une projection peut être reconstruite en rejouant tout l'Event Store (suivi via `token_entry`). Voir [[Event Store vs Projection]].

## Limite et remède
Le rejeu coûte de plus en plus cher avec le nombre d'événements. Remède prévu par Axon : les **snapshots**, une photo de l'état à un instant donné, pour ne rejouer que les événements suivants.

## Question d'entretien
> Où est stocké le solde d'un compte ?
> Nulle part. Il est recalculé à chaque chargement en rejouant les événements.

## Liens
[[Event Sourcing]] · [[Aggregate]] · [[CommandHandler vs EventSourcingHandler]]
