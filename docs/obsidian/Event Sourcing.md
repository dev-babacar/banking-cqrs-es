---
tags: [projet-03, concept, semaine-1]
aliases: [ES, Event Sourcing]
---

# Event Sourcing

## En une phrase
On ne stocke pas l'**état** d'un objet, on stocke la **suite des faits** qui y ont mené. L'état est calculé en rejouant ces faits.

## Analogie
Un relevé de compte bancaire. Avec la liste des mouvements, on reconstruit le solde à n'importe quelle date. Avec seulement le solde final, on ne peut rien reconstruire.

## Exemple concret
| # | Événement | Données |
|---|---|---|
| 0 | `AccountOpenedEvent` | titulaire, solde initial 100 |
| 1 | `MoneyDepositedEvent` | 200 |
| 2 | `MoneyWithdrawnEvent` | 250 |

Solde = 100 + 200 − 250 = **50**. Aucune colonne `balance` n'existe dans l'Event Store.

## Règles
- Un événement est **immuable** : jamais modifié, jamais supprimé.
- L'Event Store est **append-only** : uniquement des `INSERT`.
- Une erreur se corrige par un **nouvel événement** (compensation), pas par une modification.

## Avantages
- Historique complet et audit gratuits.
- Solde à une date précise : on rejoue jusqu'à cette date (semaine 4).
- On peut reconstruire une projection depuis zéro.

## Coûts
- Plus de concepts à maîtriser.
- Les événements déjà écrits sont un **contrat à long terme** : on ne renomme pas un champ à la légère.
- Pour lire, on a besoin de projections (voir [[CQRS]]).

## Dans mon projet
- Table `domain_event_entry`, créée par Hibernate (entités JPA fournies par Axon).
- Optimisation prévue par Axon : les *snapshots* (`snapshot_event_entry`), pour éviter de rejouer des milliers d'événements.

## Question d'entretien
> Pourquoi ne pas simplement avoir une colonne `balance` ?
> Parce qu'on perdrait le « pourquoi » : qui a retiré quoi, quand. Avec l'Event Sourcing, le solde est une conséquence, l'historique est la vérité.

## Liens
[[Replay]] · [[Event Store vs Projection]] · [[Commande vs Evenement]] · [[Aggregate]]
