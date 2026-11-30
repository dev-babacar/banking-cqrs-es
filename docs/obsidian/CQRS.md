---
tags: [projet-03, concept, semaine-1]
aliases: [CQRS, Command Query Responsibility Segregation]
---

# CQRS

## En une phrase
Séparer strictement le chemin d'**écriture** (commandes) du chemin de **lecture** (requêtes), avec des modèles de données différents.

## Les deux côtés
| | Côté commande (write) | Côté requête (read) |
|---|---|---|
| Rôle | Faire respecter les règles métier | Répondre vite, sous la bonne forme |
| Objet central | L'[[Aggregate]] | Une projection (table SQL) |
| Données | [[Event Sourcing]] : événements | Tables de lecture, ex. `account_view` |
| Dans le projet | Semaines 1-2 (fait) | Semaine 3 (à venir) |

## Pourquoi séparer
Écrire demande de la cohérence et des validations. Lire demande de la vitesse, du filtrage, de la pagination. Une seule table pour les deux est toujours un compromis ; CQRS supprime le compromis.

## Piège : la cohérence éventuelle
La projection est mise à jour **après** l'écriture de l'événement. Pendant un court instant, une lecture peut renvoyer l'ancienne valeur. C'est le prix à payer, et il faut savoir l'expliquer.

## CQRS ≠ Event Sourcing
Ce sont deux idées indépendantes. On peut faire du CQRS sans Event Sourcing, et inversement. Axon fournit les deux ensemble, et ils se complètent bien : les événements alimentent naturellement les projections.

## Question d'entretien
> CQRS, c'est juste avoir un `Controller` pour lire et un autre pour écrire ?
> Non. Ce sont deux **modèles** différents, avec leur propre stockage possible. Séparer les contrôleurs seuls ne suffit pas.

## Liens
[[Event Store vs Projection]] · [[Commande vs Evenement]] · [[Aggregate]]
