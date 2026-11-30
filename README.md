# Hôtel Blue Castel – Application de gestion hôtelière (Java Swing) 🏨

Application de bureau de gestion d'hôtel développée en **Java** avec **Swing**, selon l'architecture **MVC** : réservations, clients, chambres, personnel, séjours et facturation.

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/Interface-Swing-blue)
![Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven&logoColor=white)

> **Projet réalisé en équipe.** Le code source complet se trouve dans le dépôt de l'équipe :
> 👉 **[Nessynw/Hostel-Management](https://github.com/Nessynw/Hostel-Management)**

## ✨ Fonctionnalités

- **Espace client** : réservation de chambres (simple ou double), choix des dates avec calendrier
- **Espace personnel** : authentification, ajout, affichage et suppression d'employés
- **Gestion des chambres** : état des chambres (libre, occupée)
- **Séjours** : suivi des consommations du minibar et des interventions
- **Facturation** : calcul et validation de la facture d'un séjour

## 🏗️ Architecture (MVC)

```
src/main/java/
├── Model/       # Hotel, Chambre (Simple / Double), Client, Employe (Receptionniste, AgentE),
│                # Reservation → Sejour, Consommation, Produit, Intervention
├── Vue/         # Écrans Swing : Accueil, Authentification, InterfaceClient, InterfacePersonnel,
│                # ReservationForm, DateReservation, EtatChambres, FacturePanel, MiniBarPanel…
├── Controler/   # Contrôleurs des boutons et validation (ControlerReservation, ValidateurEmploye…)
└── Main.java    # Point d'entrée
```

Points de conception : **héritage** (Personne → Client / Employe → Receptionniste, AgentE ; Chambre → ChambreSimple / ChambreDouble ; Reservation → Sejour), séparation **Modèle / Vue / Contrôleur**.

## 🚀 Lancer le projet

```bash
git clone https://github.com/Nessynw/Hostel-Management.git
cd Hostel-Management
mvn package
java -cp target/classes Main
```

Prérequis : **Java 21** et **Maven** (dépendance : JCalendar pour le choix des dates).

## 🛠️ Technologies

**Java** · **Swing** · **Maven** · **JCalendar** · Programmation orientée objet · MVC
