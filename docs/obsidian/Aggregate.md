---
tags: [projet-03, concept, semaine-1]
aliases: ["@Aggregate", Agrégat, Aggregate]
---

# Aggregate (agrégat)

## En une phrase
Une entité métier qui est la **seule** à décider si une commande est acceptée. Tout son cycle de vie passe par des événements.

## `@Aggregate` est une annotation, pas une classe à hériter
- Je ne crée **pas** de fichier `Aggregate.java`.
- Je crée **ma** classe (`BankAccount`) et je pose `@Aggregate` dessus, comme `@Service` ou `@RestController`.
- Axon scanne les classes annotées au démarrage, par réflexion.
- Avantage : `BankAccount` reste une classe Java normale, sans couplage d'héritage.

## Les éléments d'un agrégat Axon
| Élément | Rôle |
|---|---|
| `@Aggregate` | Dit à Axon de traiter la classe par événements |
| `@AggregateIdentifier` | Champ qui identifie le compte (`accountId`) |
| Constructeur vide `protected` | Axon l'utilise pour créer une instance vierge avant le [[Replay]] |
| Constructeur `@CommandHandler` | Reçoit la commande qui **crée** l'agrégat |
| Méthodes `@CommandHandler` | Reçoivent les commandes sur un agrégat **existant** |
| `@EventSourcingHandler` | Appliquent les événements sur l'état |

Détail des deux types de handlers : [[CommandHandler vs EventSourcingHandler]].

## Frontière de cohérence
Une commande traite **un seul** agrégat à la fois. Axon verrouille l'agrégat pendant le traitement, et l'Event Store refuse deux événements avec le même numéro de séquence pour un même compte. Deux retraits simultanés ne peuvent donc pas dépasser le solde.

Conséquence pour la semaine 5 : un virement touche **deux** agrégats, donc pas de transaction unique. C'est le rôle de la Saga.

## Un compte n'existe que s'il a au moins un événement
Dépôt sur un compte inexistant → `AggregateNotFoundException` : Axon n'a aucun événement à rejouer.

## Dans mon projet
`domain/account/BankAccount.java`

## Question d'entretien
> Pourquoi une annotation plutôt qu'une classe de base ?
> Pour ne pas coller le domaine au framework : une seule super-classe possible en Java, et changer d'outil ne force pas à réécrire la hiérarchie.

## Liens
[[Event Sourcing]] · [[Replay]] · [[Commande vs Evenement]]
