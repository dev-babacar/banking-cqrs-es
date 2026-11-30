# Architecture — diagrammes UML

Les diagrammes sont écrits en [Mermaid](https://mermaid.js.org/), GitHub les affiche directement.
Les composants marqués « semaine N » ne sont pas encore codés : ils servent de fil conducteur.

## Légende

**Diagramme de classes**
- `<<Stéréotype>>` : rôle architectural de la classe
- `-` : privé · `+` : public
- `-->` : association, référence durable stockée dans un champ
- `..>` : dépendance, usage ponctuel
- `..|>` : implémentation d'une interface

**Diagramme de séquence**
- `actor` : acteur externe · `participant` : composant interne
- `->>` : appel synchrone · `-->>` : retour
- `alt / else / end` : branchement conditionnel

## 1. Vue d'ensemble des couches

```mermaid
flowchart LR
    C["Client"] --> W["adapter in web : Controller (semaine 7)"]
    W --> P["application port in : UseCase"]
    P --> S["AccountApplicationService"]
    S --> G["CommandGateway (Axon)"]
    G --> A["BankAccount (aggregate)"]
    A --> E[("Event Store PostgreSQL")]
    E --> H["adapter in event : projection (semaine 3)"]
    H --> R[("account_view (semaine 3)")]
    W -. lecture .-> R
```

## 2. Domaine : agrégat, commandes, événements

```mermaid
classDiagram
    class BankAccount {
        <<Aggregate>>
        -String accountId
        -String ownerName
        -Money balance
        +BankAccount(OpenAccountCommand)
        +handle(DepositMoneyCommand) void
        +handle(WithdrawMoneyCommand) void
        +on(AccountOpenedEvent) void
        +on(MoneyDepositedEvent) void
        +on(MoneyWithdrawnEvent) void
    }
    note for BankAccount "Constructeur et handle : CommandHandler, ils valident. Les on : EventSourcingHandler, ils modifient l'état."

    class Money {
        <<ValueObject>>
        -BigDecimal amount
        +add(Money) Money
        +subtract(Money) Money
        +isNegative() boolean
        +isPositive() boolean
        +isGreaterThanOrEqualTo(Money) boolean
    }

    class OpenAccountCommand {
        <<Command>>
        +String accountId
        +String ownerName
        +Money initialBalance
    }
    class DepositMoneyCommand {
        <<Command>>
        +String accountId
        +Money amount
    }
    class WithdrawMoneyCommand {
        <<Command>>
        +String accountId
        +Money amount
    }

    class AccountOpenedEvent {
        <<Event>>
        +String accountId
        +String ownerName
        +Money initialBalance
    }
    class MoneyDepositedEvent {
        <<Event>>
        +String accountId
        +Money amount
    }
    class MoneyWithdrawnEvent {
        <<Event>>
        +String accountId
        +Money amount
    }

    class InsufficientBalanceException {
        <<Exception>>
    }

    BankAccount ..> OpenAccountCommand : handles
    BankAccount ..> DepositMoneyCommand : handles
    BankAccount ..> WithdrawMoneyCommand : handles
    BankAccount ..> AccountOpenedEvent : applies
    BankAccount ..> MoneyDepositedEvent : applies
    BankAccount ..> MoneyWithdrawnEvent : applies
    BankAccount ..> InsufficientBalanceException : throws
    BankAccount --> Money : balance
```

## 3. Couche application : ports d'entrée et service

```mermaid
classDiagram
    class OpenAccountUseCase {
        <<interface>>
        +openAccount(String, Money) String
    }
    class DepositMoneyUseCase {
        <<interface>>
        +deposit(String, Money) void
    }
    class WithdrawMoneyUseCase {
        <<interface>>
        +withdraw(String, Money) void
    }
    class AccountApplicationService {
        <<Service>>
        -CommandGateway commandGateway
    }
    class CommandGateway {
        <<Axon>>
        +sendAndWait(Object)
    }

    AccountApplicationService ..|> OpenAccountUseCase
    AccountApplicationService ..|> DepositMoneyUseCase
    AccountApplicationService ..|> WithdrawMoneyUseCase
    AccountApplicationService --> CommandGateway : commandGateway
```

## 4. Séquence : ouverture de compte

```mermaid
sequenceDiagram
    actor Client
    participant API as AccountController
    participant Svc as AccountApplicationService
    participant CG as CommandGateway
    participant Agg as BankAccount (Aggregate)
    participant ES as Event Store (PostgreSQL)
    participant Proj as AccountProjectionHandler

    Client->>API: POST /accounts
    API->>Svc: openAccount(ownerName, initialBalance)
    Svc->>Svc: génère accountId (UUID)
    Svc->>CG: sendAndWait(OpenAccountCommand)
    CG->>Agg: crée l'agrégat via le constructeur CommandHandler
    alt validation échouée
        Agg-->>CG: IllegalArgumentException
        CG-->>Svc: exception
        Svc-->>API: exception
        API-->>Client: 400 Bad Request
    else validation réussie
        Agg->>Agg: apply(AccountOpenedEvent)
        Agg->>ES: persiste l'événement
        ES-->>Proj: publie AccountOpenedEvent
        Proj->>Proj: crée la ligne account_view (semaine 3)
        CG-->>Svc: succès
        Svc-->>API: accountId
        API-->>Client: 201 Created
    end
```

## 5. Séquence : retrait d'argent

```mermaid
sequenceDiagram
    actor Client
    participant API as AccountController
    participant Svc as AccountApplicationService
    participant CG as CommandGateway
    participant ES as Event Store (PostgreSQL)
    participant Agg as BankAccount (Aggregate)

    Client->>API: POST /accounts/:id/withdrawals
    API->>Svc: withdraw(accountId, amount)
    Svc->>CG: sendAndWait(WithdrawMoneyCommand)
    CG->>ES: charge les événements du compte
    ES-->>CG: AccountOpenedEvent, MoneyDepositedEvent, ...
    CG->>Agg: rejoue les EventSourcingHandler (reconstruit balance)
    CG->>Agg: handle(WithdrawMoneyCommand)
    alt montant nul ou négatif
        Agg-->>API: IllegalArgumentException
        API-->>Client: 400 Bad Request
    else solde insuffisant
        Agg-->>API: InsufficientBalanceException
        API-->>Client: 422 Unprocessable Entity
    else retrait valide
        Agg->>Agg: apply(MoneyWithdrawnEvent)
        Agg->>ES: persiste l'événement
        API-->>Client: 200 OK
    end
```
