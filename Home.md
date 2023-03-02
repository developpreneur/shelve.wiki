# Présentation du projet Shelve

## But de l’application

Il s’agit d’une application permettant de gérer son stocks alimentaire afin de savoir à tout moment ce que nous avons dans nos placards.

Dans un premier temps, l’application permettra uniquement la gestion de son stock (ajout et retrait d'aliments). Des itérations futures sont prévu afin de rajouter des fonctionnalités supplémentaires.

## Relation entre les entités
```mermaid
---
title: Entity diagram
---
erDiagram
    Food 1--1+ SealedStock : "sealed stock"
    Food 1--1+ UnitStock : "unit stock"
    Food {
        integer id PK
        string name
    }
    SealedStock {
        integer id PK
        integer foodId FK
        integer locationId FK
        string barCode
        string brand
        number quantity
        QuantityUnitEnum unit
        Date expiryDate
        Date purchaseDate
    }
    UnitStock {
        integer id PK
        integer foodId FK
        integer locationId FK
        number quantity
        QuantityUnitEnum unit
        Date expiryDate
        Date purchaseDate
    }

```

## Ecrans

Une maquette des écrans est en cours de réalisation sur Figma. Si vous avez des compétences en design et souhaitez collaborer, [contactez-moi](https://discord.gg/k5Ejre7k) 😁.