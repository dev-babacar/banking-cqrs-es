---
tags: [projet-03, test, semaine-1, semaine-2]
aliases: [AggregateTestFixture, given when then Axon]
---

# AggregateTestFixture

## En une phrase
Un outil Axon pour tester un [[Aggregate]] **en mémoire**, sans Spring, sans base de données.

## Given / When / Then
| Étape | Signification | Exemples |
|---|---|---|
| **given** | L'**historique** d'événements existant | `givenNoPriorActivity()`, `given(event1, event2)` |
| **when** | La commande envoyée | `when(new DepositMoneyCommand(...))` |
| **then** | Ce qui est attendu | `expectEvents(...)`, `expectException(...)`, `expectNoEvents()` |

## Exemple
```java
fixture.given(
        new AccountOpenedEvent("acc-123", "Fatou Diop", Money.of(100)),
        new MoneyDepositedEvent("acc-123", Money.of(200)))
    .when(new WithdrawMoneyCommand("acc-123", Money.of(250)))
    .expectEvents(new MoneyWithdrawnEvent("acc-123", Money.of(250)));
```
Ce test prouve le [[Replay]] : 100 + 200 = 300, donc 250 est autorisé.

## Ce que j'ai appris
- `given` prend des **événements**, jamais des commandes.
- Les longues traces `WARN` dans la console sont **normales** : Axon logue l'exception même quand le test l'attend. Le test est vert si `exit code 0`.
- `expectEvents` compare les événements par leurs champs : un champ `Instant.now()` rend la comparaison impossible. D'où la suppression de `openedAt` ([[Commande vs Evenement]]).
- `Money` est normalisé à 2 décimales pour que l'égalité fonctionne ([[Money - Value Object]]).
- `@ParameterizedTest` + `@ValueSource` évite de dupliquer un test pour `0` et `-50`.

## Ce que ce test ne couvre pas
La persistance réelle, les projections, la sérialisation. Ça viendra avec les tests d'intégration Testcontainers (semaine 3).

## Dans mon projet
`BankAccountTest` : 14 tests passants (ouverture, dépôt, retrait, replay sur plusieurs événements).

## Liens
[[Aggregate]] · [[Replay]] · [[CommandHandler vs EventSourcingHandler]]
