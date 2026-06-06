# 📱 Notes App Android — Room + MVVM

> Application Android moderne de gestion de notes développée en Java avec l’architecture MVVM, Room Database et LiveData.

---

## Développeuse

**CHAIMAA ELGADAOUI**

---

## Présentation du projet

Ce projet est une application Android de type **gestion de notes**, développée dans le cadre d’un TP académique.

L’objectif est de mettre en pratique une architecture moderne et propre basée sur **MVVM (Model - View - ViewModel)** avec une base de données locale **Room**.

L’application permet de créer, afficher et supprimer des notes tout en garantissant une **mise à jour automatique de l’interface utilisateur** grâce à LiveData.
--- 
## Démo de l’application

Lien vers la démonstration de l’application :  
[Voir la démo](./demo_LAB19mobile.mp4)

> La vidéo montre le fonctionnement complet de l’application : ajout, suppression et affichage des notes en temps réel.
---

## ✨ Fonctionnalités

- Ajouter une note (titre + description)
- Afficher les notes dans une liste RecyclerView
- Supprimer une note par clic long
- Supprimer toutes les notes
- Sauvegarde locale avec Room Database
- Mise à jour automatique de l’interface (LiveData)
-  Interface moderne et fluide (style Material Design)

---

## Architecture du projet (MVVM)

L’application suit une architecture propre et structurée :
Interface utilisateur (Activity)
↓
ViewModel
↓
Repository
↓
Room Database (DAO + Entity)


---

## Rôle des composants

- **Entity (Note)** : représente la table de la base de données
- **DAO** : contient les requêtes SQL (insert, delete, select)
- **Room Database** : base de données locale SQLite
- **Repository** : intermédiaire entre ViewModel et Room
- **ViewModel** : gère les données de l’interface utilisateur
- **RecyclerView Adapter** : affiche les notes sous forme de liste

---

## Technologies utilisées

- Java ☕
- Android SDK
- Room Persistence Library
- LiveData
- ViewModel
- RecyclerView
- Material Design Components

---


---

## 🔄 Fonctionnement de l’application

1. L’utilisateur saisit une note (titre + description)
2. L’Activity envoie la demande au ViewModel
3. Le ViewModel transmet au Repository
4. Le Repository communique avec Room
5. La base de données met à jour les données
6. LiveData notifie automatiquement l’interface
7. Le RecyclerView se met à jour instantanément

---

## 🎨 Interface utilisateur

L’application adopte un design moderne inspiré des applications mobiles actuelles :

- Style type Google Keep 📒
- Cartes (CardView) pour chaque note
- Couleur principale personnalisée : `#7F1734`
- Interface claire, épurée et responsive
- Expérience utilisateur fluide

---

## 🧪 Tests effectués

- ✔ Ajout de plusieurs notes
- ✔ Suppression individuelle (clic long)
- ✔ Suppression globale
- ✔ Persistance des données après redémarrage
- ✔ Mise à jour automatique de l’interface

---

## Compétences acquises

- Compréhension de l’architecture MVVM
- Utilisation de Room pour la persistance locale
- Gestion de LiveData et ViewModel
- Séparation des responsabilités dans une application Android
- Création d’une interface utilisateur moderne

---


---

## Objectif du projet

Développer une application Android structurée, maintenable et proche d’une application professionnelle en utilisant les bonnes pratiques modernes de développement mobile.

---

