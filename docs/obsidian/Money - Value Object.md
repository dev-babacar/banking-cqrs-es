---
tags: [projet-03, ddd, semaine-1, semaine-2]
aliases: [Money, Value Object]
---

# Money (Value Object)

## En une phrase
Un objet défini **par sa valeur**, immuable, qui représente un montant. Deux `Money` de même montant sont interchangeables.

## Pourquoi pas un simple `BigDecimal` partout
- On centralise les règles (échelle, arrondi, signe) à un seul endroit.
- Le code lit mieux : `balance.isGreaterThanOrEqualTo(amount)`.
- Impossible d'oublier de normaliser.

## Choix techniques
- `record` Java : immuable par nature, cohérent avec la philosophie des événements.
- **Toujours 2 décimales** (`setScale(2, HALF_UP)`) : `BigDecimal.equals()` distingue `100.0` de `100.00`, donc sans normalisation, deux montants identiques pourraient ne pas être égaux.
- Les comparaisons de solde utilisent `compareTo`, pas `equals`.
- Méthodes : `add`, `subtract`, `isNegative`, `isPositive`, `isGreaterThanOrEqualTo`.

## Point d'attention honnête
`Money.of(double)` est pratique pour les tests, mais un `double` n'est pas fait pour l'argent. Pour du code de production (API REST, semaine 7), on construira `Money` depuis un `BigDecimal` ou une `String`.

## Valeur contre entité
Un `Money` n'a pas d'identité. Un `BankAccount` en a une (`accountId`) : c'est ce qui en fait une entité/un agrégat, voir [[Aggregate]].

## Liens
[[AggregateTestFixture]] · [[Aggregate]]
