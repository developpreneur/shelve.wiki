# Présentation du projet Shelve

## But de l’application

Il s’agit d’une application permettant de gérer son stocks alimentaire afin de savoir à tout moment ce que nous avons dans nos placards.

Dans un premier temps, l’application permettra uniquement la gestion de son stock (ajout et retrait d'aliments). Des itérations futures sont prévu afin de rajouter des fonctionnalités supplémentaires.

## Cas d'utilisation de l'application
L'état d'avancement de l'implémentation est consultable [ici](/Jintus-live-projects/shelve/issues/11)

FigJam disponible [ici](https://www.figma.com/file/BDeNh7TvrQVKYh7GyBTa2g/Gestion-de-stock?node-id=0%3A1&t=HP7i1XoMv61Zjgcf-1)
<img width="2770" alt="Gestion de stock" src="https://user-images.githubusercontent.com/23578924/222578788-fa7532fb-0277-4cad-a81f-52073a2253e4.png">

## Relation entre les entités
```mermaid
---
title: Entity diagram
---
erDiagram
Food 1--1+ SealedStock : "sealed stock"
Food 1--1+ UnitStock : "unit stock"
Food 1--1+ LooseContainer : "loose stock"
SealedStock 1--1 Location: "located"
UnitStock 1--1 Location: "located"
LooseContainer 1--1 Location: "located"
LooseContainer zero or one--zero or one CustomBarCode: "identify"
Food 0+--0+ FoodCategory: "groups"

Food {
integer id PK
string name
FoodCategory[] categories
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

LooseContainer {
integer id PK
integer foodId FK
integer locationId FK
integer customBarCode FK "nullable"
integer fullQuantity
QuantityUnitEnum unit
float currentPercentage
}

Location {
integer id PK
string name
}

CustomBarCode {
string code PK
integer looseContainerId FK "nullable"
string color
}

FoodCategory {
integer id PK
string translateKey "nullable"
string customName "nullable"
Food[] foods
}
```
Où `QuantityUnitEnum` est une énumération de : `GRAM`, `LITER` et `UNIT`

## Entitées GraphQL

```mermaid
---
title: Type GraphQL
---
classDiagram

Food "1" -- "0..n" Stock
Food "0..n" -- "0..n" FoodCategory
Location "1" -- "0..n" Stock
LooseContainer "0..1" -- "0..1" CustomBarCode
Stock --> "1" Quantity
SealedStock --|> Stock
UnitStock --|> Stock
LooseContainer --|> Stock

class Food {
Int! id
String! name
[Stock!]! stock
[FoodCategory!]! categories
}

class FoodCategory {
Int! id
String translateKey
String customName
[Food!]! foods
}

class Stock {
Int! id
Food! food
Location! location
Quantity! quantity
}

class SealedStock {
String! barCode
String! brand
String! expiryDate
String! purchaseDate
}

class UnitStock {
String! expiryDate
String! purchaseDate
}

class LooseContainer {
CustomBarCode customBarCode
Quantity! fullQuantity
Float! currentPercentage
}

class Location {
Int! id
String! name
[Stock!]! stock
}

class Quantity {
Float! value
QuantityUnit! unit
}

class QuantityUnit {
GRAM
LITER
UNIT
}

class CustomBarCode {
String! code
LooseContainer looseContainer
String! color
}

class ProductInformation {
String! code
String! brand
String! name
}

class Query {
productsInformation(barCodes: [String!]!) [ProductInformation!]!
}

class CreateFoodInput {
String! name
[Int!]! categoryIds
}



class Mutation {
createFood(food: CreateFoodInput) Food!
}
```

## Ecrans

Une maquette des écrans est en cours de réalisation sur Figma. Si vous avez des compétences en design et souhaitez collaborer, [contactez-moi](https://discord.gg/k5Ejre7k) 😁.