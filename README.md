# Station météorologique

**Simulation d'une station météorologique en C++ utilisant le patron de conception Observateur (Observer).**

## Présentation du projet

Ce projet consiste à développer une simulation de station météorologique en C++ capable de collecter des données telles que la température, l'humidité et la pression atmosphérique, puis de transmettre automatiquement ces informations à différents affichages.

Il repose sur le patron de conception **Observateur (Observer)**, qui permet de notifier automatiquement les différents affichages lorsqu'une nouvelle mesure météorologique est disponible.

## Fonctionnalités

La simulation propose trois affichages qui se mettent automatiquement à jour lors de l'acquisition de nouvelles données météorologiques.

- **Affichage des conditions actuelles (`AffichageConditions`) :**

  - Température actuelle.
  - Humidité actuelle.
  - Pression atmosphérique actuelle.

- **Affichage des statistiques (`AffichageStatistiques`) :**

  - Températures minimale, maximale et moyenne.
  - Humidité minimale, maximale et moyenne.
  - Pression minimale, maximale et moyenne.

- **Affichage des prévisions (`AffichagePrevisions`) :**

  - Estimation simple de l'évolution météorologique à partir des variations de pression atmosphérique.

## Concepts et notions abordés

- Programmation orientée objet en C++.
- Classes abstraites et interfaces.
- Héritage et polymorphisme.
- Encapsulation.
- Patron de conception Observateur (Observer).
- Relations entre objets et communication entre composants.
- Séparation des responsabilités.

## Architecture du projet

Le projet repose sur le patron de conception Observateur (Observer).

Son fonctionnement s'organise autour de trois éléments principaux :

1. **Sujet (`Sujet`) :** interface abstraite permettant de gérer les observateurs.
2. **Observateur (`Observateur`) :** interface abstraite définissant le mécanisme de mise à jour.
3. **Données météorologiques (`DonneesMeteo`) :** composant central qui conserve les mesures et notifie les différents affichages lorsqu'elles changent.

Les trois affichages implémentent le rôle d'observateurs et reçoivent automatiquement les nouvelles mesures.

## Structure du projet

```text
Weather-Station/
│
├── Observateur.h
├── Sujet.h
│
├── DonneesMeteo.h
├── DonneesMeteo.cpp
│
├── StationMeteo.h
├── StationMeteo.cpp
│
├── AffichageConditions.h
├── AffichageConditions.cpp
│
├── AffichageStatistiques.h
├── AffichageStatistiques.cpp
│
├── AffichagePrevisions.h
├── AffichagePrevisions.cpp
│
├── main.cpp
├── .gitignore
└── README.md
```

## Technologies et outils utilisés

| Technologie                 | Utilisation                    |
| --------------------------- | ------------------------------ |
| C++                         | Développement de la simulation |
| C++11 ou version ultérieure | Norme du langage               |
| g++                         | Compilation du programme       |
| MinGW                       | Compilation sous Windows       |

## Installation et exécution

### Prérequis

- Un compilateur C++ compatible avec C++11 ou une version ultérieure.
- g++ (MinGW sous Windows).
- Un terminal de commande.

### Cloner le dépôt

```bash
git clone https://github.com/hichamzouhair/Weather-Station.git
cd Weather-Station
```

### Compilation sous Windows

```bash
g++ main.cpp DonneesMeteo.cpp StationMeteo.cpp AffichageConditions.cpp AffichageStatistiques.cpp AffichagePrevisions.cpp -o StationMeteo.exe
```

### Exécution sous Windows

```bash
StationMeteo.exe
```

### Compilation sous Linux et macOS

```bash
g++ main.cpp DonneesMeteo.cpp StationMeteo.cpp AffichageConditions.cpp AffichageStatistiques.cpp AffichagePrevisions.cpp -o StationMeteo
```

### Exécution sous Linux et macOS

```bash
./StationMeteo
```

## Auteur

**Hicham Zouhair**
