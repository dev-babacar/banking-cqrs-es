---
tags: [projet-03, concept, semaine-1]
aliases: [Event Store, Projection, Read model]
---

# Event Store vs Projection

| | Event Store | Projection (read model) |
|---|---|---|
| Contenu | Les événements bruts | L'état déjà calculé |
| Modifiable | **Jamais** (INSERT seulement) | Oui, mise à jour à chaque événement |
| Sert à | Écrire : recharger un agrégat | Lire vite |
| Recalculable | Non, c'est la vérité | **Oui**, en rejouant l'Event Store |
| Exemple | `domain_event_entry` | `account_view` (semaine 3) |

## Le lien
```
MoneyDepositedEvent ──► Event Store (INSERT)
        └──────────────► @EventHandler de projection ──► met à jour account_view
```

## Les tables que j'ai vues dans DBeaver
| Table | Rôle |
|---|---|
| `domain_event_entry` | Les événements |
| `snapshot_event_entry` | Les snapshots (optimisation) |
| `token_entry` | Jusqu'où chaque projection a lu le flux d'événements |
| `saga_entry`, `association_value_entry` | État des Sagas (virements, semaines 5-6) |
| `dead_letter_entry` | Événements en échec de traitement |
| `flyway_schema_history` | Suivi des migrations Flyway (aucune écrite pour l'instant) |

## Qui crée quelles tables
- **Tables Axon** : créées par Hibernate au démarrage de mon application (`ddl-auto: update`), car Axon fournit des entités JPA mais aucun script SQL.
- **Mes futures tables de projection** : créées par moi avec Flyway.
- **`keycloak_db`** : créée par Keycloak lui-même, sans aucun lien avec mon code.

## Cohérence éventuelle
La projection peut avoir un léger retard sur l'Event Store. Voir [[CQRS]].

## Question d'entretien
> Si la projection est corrompue, que fait-on ?
> On la supprime et on la reconstruit en rejouant l'Event Store. Elle est jetable, la vérité est ailleurs.

## Liens
[[Event Sourcing]] · [[CQRS]] · [[Replay]]
