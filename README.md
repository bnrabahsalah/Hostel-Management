# Hôtel Blue Castel – Application de gestion hôtelière (Java Swing)

Application de bureau de gestion d'hôtel développée en Java avec Swing, selon l'architecture MVC : réservations, clients, chambres, personnel, séjours et facturation.

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/Interface-Swing-blue)
![Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven&logoColor=white)

> **Projet réalisé en équipe.** Le code source complet se trouve dans le dépôt de l'équipe :
> **[Nessynw/Hostel-Management](https://github.com/Nessynw/Hostel-Management)**

## Objectif

- Informatiser la gestion quotidienne d'un hôtel : réservations, séjours et facturation.
- Appliquer la programmation orientée objet (héritage, encapsulation) sur un cas concret.
- Structurer une application de bureau selon le modèle MVC.

## Fonctionnalités

- **Espace client** : réservation de chambres (simple ou double), choix des dates avec un calendrier.
- **Espace personnel** : authentification, ajout, affichage et suppression d'employés.
- **Gestion des chambres** : état des chambres (libre, occupée).
- **Séjours** : suivi des consommations du minibar et des interventions.
- **Facturation** : calcul et validation de la facture d'un séjour.

## Architecture

**Modèle** : `Hotel`, `Chambre` (Simple / Double), `Client`, `Employe` (Receptionniste, AgentE), `Reservation` → `Sejour`, `Consommation`, `Produit`, `Intervention`.

**Vue** : écrans Swing (Accueil, Authentification, InterfaceClient, InterfacePersonnel, ReservationForm, DateReservation, EtatChambres, FacturePanel, MiniBarPanel…).

**Contrôleur** : gestion des actions et validation des saisies (ControlerReservation, ValidateurEmploye…).

Points de conception : héritage (Personne → Client / Employe → Receptionniste, AgentE ; Chambre → ChambreSimple / ChambreDouble ; Reservation → Sejour) et séparation Modèle / Vue / Contrôleur.

## Structure du projet

```
src/main/java/
├── Model/       # Classes métier
├── Vue/         # Écrans Swing
├── Controler/   # Contrôleurs et validation
└── Main.java    # Point d'entrée
```

## Installation

1. Installer **Java 21** et **Maven**.
2. Cloner le dépôt de l'équipe :
   ```bash
   git clone https://github.com/Nessynw/Hostel-Management.git
   cd Hostel-Management
   ```
3. Compiler et lancer :
   ```bash
   mvn package
   java -cp target/classes Main
   ```
   Dépendance utilisée : JCalendar (choix des dates).

## Valeur du projet

L'application reproduit le fonctionnement réel d'un hôtel, de la réservation à la facture. Elle montre la conception d'un modèle objet complet et l'organisation d'une interface graphique selon MVC, dans un projet mené en équipe.

## Améliorations futures

- Enregistrer les données dans une base de données (MySQL ou PostgreSQL).
- Ajouter des statistiques d'occupation et de chiffre d'affaires.
- Ajouter des tests unitaires (JUnit).
- Exporter les factures en PDF.

## Technologies

Java · Swing · Maven · JCalendar · Programmation orientée objet · MVC
