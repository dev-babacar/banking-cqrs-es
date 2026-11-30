---
tags: [projet-03, concept, semaine-1, regle-d-or]
aliases: ["@CommandHandler", "@EventSourcingHandler", Règle d'or]
---

# @CommandHandler vs @EventSourcingHandler

## La règle d'or
| | `@CommandHandler` | `@EventSourcingHandler` |
|---|---|---|
| Reçoit | Une commande | Un événement |
| Fait | **Valide** les règles métier | **Modifie l'état** (`this.x = ...`) |
| Peut lever une exception | Oui | **Jamais** |
| Modifie `this.balance` | **Jamais** | Oui |
| Produit | `apply(événement)` | Rien |

## Exemple : le retrait
```java
@CommandHandler
public void handle(WithdrawMoneyCommand command) {
    requirePositive(command.amount());
    if (!balance.isGreaterThanOrEqualTo(command.amount())) {
        throw new InsufficientBalanceException(accountId, balance, command.amount());
    }
    AggregateLifecycle.apply(new MoneyWithdrawnEvent(accountId, command.amount()));
}

@EventSourcingHandler
public void on(MoneyWithdrawnEvent event) {
    this.balance = this.balance.subtract(event.amount());
}
```

## Pourquoi cette séparation est vitale
- Si je modifie l'état dans le `@CommandHandler` : au prochain chargement, l'état n'est reconstruit que par les événements, donc ma modification est **perdue**.
- Si je valide ou lève une exception dans le `@EventSourcingHandler` : lors du [[Replay]], les événements passés sont rejoués. Un fait déjà accompli ne doit **jamais** pouvoir échouer, ni déclencher d'effet de bord (email, appel externe).
- Les handlers d'événements doivent être **déterministes**.

## Ce que fait `apply()`
1. Appelle immédiatement le `@EventSourcingHandler` correspondant (l'état en mémoire est à jour).
2. Enregistre l'événement pour qu'Axon le persiste à la fin du traitement, si aucune exception n'a eu lieu.

## Constructeur ou méthode ?
- Commande qui **crée** l'[[Aggregate]] (`OpenAccountCommand`) : `@CommandHandler` sur le **constructeur**.
- Commande sur un agrégat **existant** (`Deposit`, `Withdraw`) : `@CommandHandler` sur une **méthode**.

## Question d'entretien
> Pourquoi ne pas faire `this.balance = ...` directement dans le handler de commande ?
> Parce que l'état doit être le résultat du rejeu des événements. Tout changement qui ne passe pas par un événement disparaît au rechargement.

## Liens
[[Aggregate]] · [[Commande vs Evenement]] · [[Replay]]
