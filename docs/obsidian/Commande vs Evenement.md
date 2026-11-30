---
tags: [projet-03, concept, semaine-1]
aliases: [Commande contre événement, Command vs Event]
---

# Commande vs Événement

| | Commande | Événement |
|---|---|---|
| Nature | Une **intention** | Un **fait** accompli |
| Temps verbal | Impératif : `OpenAccountCommand` | Passé : `AccountOpenedEvent` |
| Peut être refusée | **Oui** | Non, déjà arrivé |
| Immuable | Sans importance | **Oui, définitivement** |
| Stockée | Non | **Oui**, dans l'Event Store |
| Ciblage | `@TargetAggregateIdentifier` | `accountId` dans les données |

## Le lien entre les deux
Une commande produit **0 à n** événements :
- `OpenAccountCommand` → `AccountOpenedEvent`
- `DepositMoneyCommand` → `MoneyDepositedEvent`
- `WithdrawMoneyCommand` → `MoneyWithdrawnEvent`, ou une exception et **aucun** événement

## Pièges
- **Nommer un événement à l'impératif.** Un événement dit ce qui s'est passé.
- **Mettre un horodatage écrit à la main** (`Instant.now()`) dans un événement. Axon enregistre déjà l'horodatage de chaque événement. L'ajouter à la main fait doublon et rend les tests impossibles à écrire, car deux `Instant.now()` ne sont jamais égaux. Leçon de la semaine 2.
- **Oublier qu'un événement est un contrat à long terme.** Une fois persisté, on ne change pas sa forme à la légère.

## Question d'entretien
> Pourquoi un retrait refusé ne crée-t-il pas un événement `WithdrawalRejected` ?
> Pour ce projet, un refus n'est pas un fait métier à conserver : c'est une exception. On pourrait en faire un événement si on voulait auditer les tentatives refusées, c'est un choix de conception.

## Liens
[[CommandHandler vs EventSourcingHandler]] · [[Aggregate]] · [[Event Sourcing]]
