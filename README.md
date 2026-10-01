# 🚗 DVLD – Système de Gestion des Permis de Conduire et des Véhicules

> **Application Desktop C# .NET complète basée sur une architecture 3-Tiers pour la numérisation et l'automatisation des services de délivrance des permis de conduire (DVLD - Driving & Vehicle Licensing Department).**

---

## 📚 Sommaire
- [🚀 À propos du projet](#-à-propos-du-projet)
- [🧱 Stack technique](#-stack-technique)
- [📁 Structure des dossiers](#-structure-des-dossiers)
- [🧩 Description des responsabilités](#-description-des-responsabilités)
- [👥 Gestion des personnes et utilisateurs](#-gestion-des-personnes-et-utilisateurs)
- [🚗 Gestion des demandes de permis local](#-gestion-des-demandes-de-permis-local)
- [🚦 Cycle séquentiel des examens de conduite](#-cycle-séquentiel-des-examens-de-conduite)
- [🌐 Services de permis avancés](#-services-de-permis-avancés)
- [🔐 Authentification et sécurité](#-authentification-et-sécurité)
- [⚙️ Paramétrages du système](#️-paramétrages-du-système)
- [🧑💻 Auteur](#-auteur)
- [📂 Clonage et exécution](#-clonage-et-exécution)

---

## 🚀 À propos du projet

**DVLD** (*Driving and Vehicle Licensing Department*) est un système d'information complet conçu pour gérer l'ensemble des processus administratifs et opérationnels liés à l'octroi et au suivi des permis de conduire.

### Fonctionnalités principales :
- 👤 **Gestion des citoyens & conducteurs** : Enregistrement, validation d'identité, historique et gestion des photos.
- 📋 **Demandes de permis local** : Dépôt et suivi des dossiers de candidature par classe de permis.
- 🎯 **Workflow d'examens à 3 étapes** : Planification, verrouillage et passage séquentiel (Vision $\rightarrow$ Écrit $\rightarrow$ Pratique).
- 🪪 **Émission initiale et cycle de vie du permis** : Délivrance, renouvellement et duplicata (perte / détérioration).
- 🌍 **Permis international** : Délivrance de permis internationaux liée au permis national actif.
- ⚖️ **Permis confisqués et amendes** : Procédure de saisie, calcul des pénalités et déblocage après paiement.
- 👥 **Gestion des utilisateurs & droits** : Contrôle d'accès des agents, changement de mot de passe et audit.

---

## 🧱 Stack technique

| Élément | Technologie |
| :--- | :--- |
| **Langage** | C# 9.0 |
| **Plateforme** | .NET Framework 4.8 / Windows Forms (WinForms) |
| **Architecture** | 3-Tier Architecture (UI, BLL, DAL) |
| **Base de données** | Microsoft SQL Server |
| **Accès aux données** | ADO.NET (`SqlConnection`, `SqlCommand`, `SqlDataReader`, Requêtes paramétrées) |
| **Composants d'interface** | Custom `UserControl` réutilisables & DatagridViews dynamiques |
| **IDE recommandé** | Visual Studio 2019 / 2022 |

---

## 📁 Structure des dossiers

```text
DVLD Project Final/
├── Project/
│   ├── DVLD/                     # 🖥️ Couche Présentation (Presentation Layer - UI)
│   │   ├── Applications/         # IHM des demandes (Permis local, international, renouvellement...)
│   │   ├── Drivers/              # IHM de consultation et gestion des conducteurs
│   │   ├── Licenses/             # IHM des permis, historique et fiches de détails
│   │   ├── Login/                # Écran d'authentification et gestion de session
│   │   ├── People/               # IHM de gestion des citoyens (Ajout, modification, recherche)
│   │   ├── Tests/                # IHM de prise de rendez-vous et saisie des résultats d'examens
│   │   ├── User/                 # IHM d'administration des comptes utilisateurs internes
│   │   ├── Global Classes/       # Classes globales (Session, validation regex, utilitaires images)
│   │   └── Program.cs            # Point d'entrée principal de l'application WinForms
│   │
│   ├── DVLD_Buisness/            # 🧠 Couche Métier (Business Logic Layer - BLL)
│   │   ├── clsPerson.cs          # Entité & logique métier Citoyen
│   │   ├── clsUser.cs            # Entité & logique métier Utilisateur / Authentification
│   │   ├── clsDriver.cs          # Entité & logique métier Conducteur
│   │   ├── clsApplication.cs     # Classe de base pour toutes les demandes administratives
│   │   ├── clsLocalDrivingLicenseApplication.cs # Demande de permis local & validation des tests
│   │   ├── clsInternationalLicense.cs           # Gestion des permis internationaux
│   │   ├── clsLicense.cs         # Cycle de vie du permis (Création, renouvellement, remplacement)
│   │   ├── clsDetainedLicense.cs # Gestion des permis confisqués et amendes
│   │   └── clsTest.cs / clsTestAppointment.cs # Gestion des rendez-vous et passages de tests
│   │
│   └── DVLD_DataAccess/          # 💾 Couche Accès Données (Data Access Layer - DAL)
│       ├── clsDataAccessSettings.cs # Configuration de la chaîne de connexion SQL
│       ├── clsPersonData.cs      # Requêtes SQL CRUD pour les personnes
│       ├── clsUserData.cs        # Requêtes SQL pour les utilisateurs
│       ├── clsLicenseData.cs     # Requêtes SQL pour les permis
│       └── ...
└── README.md
```

---

## 🧩 Description des responsabilités

| Couche | Rôle & Responsabilité |
| :--- | :--- |
| **DVLD (UI)** | Reçoit les interactions de l'utilisateur, contrôle la saisie, affiche les données via des UserControls personnalisés et communique exclusivement avec la couche Métier. |
| **DVLD_Buisness (BLL)** | Applique l'ensemble des règles métier (vérification d'âge, prérequis de tests, validité de permis, héritage applicatif, calculs financiers) et orchestre les opérations. |
| **DVLD_DataAccess (DAL)** | Exécute les requêtes SQL paramétrées sur SQL Server via ADO.NET brut pour des performances optimales et une sécurité anti-injections SQL. |
| **SQL Server (DB)** | Assure la persistance, l'intégrité relationnelle (clés primaires/étrangères), les contraintes d'unicité et le stockage transactionnel. |

---

## 👥 Gestion des personnes et utilisateurs

### 👤 Module Citoyens (*People*)
- Fiche d'identité complète : Nom complet (4 champs), Date de naissance, Genre, Adresse, Téléphone, Email, Pays de nationalité.
- **Numéro National unique** : Contrôle strict anti-doublon en temps réel.
- **Gestion des photos** : Renommage automatique au format GUID et stockage sécurisé dans un répertoire dédié (`C:\DVLD-People-Images\`).
- Composant réutilisable `ctrlPersonCardWithFilter` pour sélectionner ou ajouter une personne en un clic.

### 🛡️ Module Utilisateurs (*Users*)
- Comptes agents et administrateurs liés à une personne physique.
- Statut actif / inactif pour suspendre des accès sans supprimer l'historique.
- Interface de changement de mot de passe avec confirmation de l'ancien mot de passe.
- Système de mémorisation sécurisée des identifiants (*Remember Me*).

---

## 🚗 Gestion des demandes de permis local

Toute démarche d'obtention de permis suit un cycle de vie rigoureux :

1. **Création du dossier** : Choix de la personne et sélection de la catégorie de permis (*License Class*).
2. **Contrôle d'éligibilité** : Vérification de l'âge minimum requis et vérification qu'aucun permis actif ou dossier en cours n'existe déjà pour cette catégorie.
3. **Paiement des frais de dossier** : Enregistrement du montant selon le barème configuré.
4. **Attribution d'un statut** : `New` $\rightarrow$ `Completed` (après succès aux tests) ou `Cancelled` (en cas d'abandon).

---

## 🚦 Cycle séquentiel des examens de conduite

L'application intègre un moteur de validation séquentielle des épreuves :

```text
[Dossier Validé] 
       │
       ▼
 [ 1. Test de Vision ] ──(Échec)──► [ Reprogrammation avec frais de rattrapage ]
       │ (Succès)
       ▼
 [ 2. Test Écrit ]     ──(Échec)──► [ Reprogrammation avec frais de rattrapage ]
       │ (Succès)
       ▼
 [ 3. Test Pratique ]  ──(Échec)──► [ Reprogrammation avec frais de rattrapage ]
       │ (Succès)
       ▼
[ 🎉 Délivrance Initiale du Permis & Création du Profil Conducteur ]
```

- **Verrouillage automatique** : Impossible de planifier le test écrit sans valider la vision, ni le test pratique sans valider l'écrit.
- **Gestion des tentatives** : Suivi du nombre de passages par type de test et calcul automatique des frais additionnels (*Retake Test Fees*).
- **Verrouillage de rendez-vous** : Impossibilité de planifier un nouveau rendez-vous si un rendez-vous actif est déjà ouvert.

---

## 🌐 Services de permis avancés

### 🪪 1. Émission Initiale (*First Time Issue*)
- Création automatique du profil **Conducteur** (*clsDriver*) lors de la réussite du dernier test.
- Génération du permis avec date d'expiration calculée selon la durée légale de la classe.

### 🌍 2. Permis International (*International License*)
- Délivrance d'un permis international d'une durée de 1 an.
- Vérification préalable obligatoire que le candidat possède un permis national ordinaire actif et non expiré.

### 🔄 3. Renouvellement de Permis (*Renew License*)
- Vérification de l'expiration du permis actuel.
- Clôture et désactivation de l'ancien permis avec création d'un nouveau permis mis à jour.

### 📄 4. Remplacement de Permis (*Replace Lost / Damaged*)
- Traitement rapide des déclarations de perte (*Lost*) ou de détérioration (*Damaged*).
- Émission d'un duplicata conservant la date d'expiration initiale.

### 🛑 5. Saisie & Libération (*Detain & Release License*)
- Mise sous séquestre d'un permis avec saisie de l'amende (*Fine Fees*).
- Recherche et blocage automatique de toute opération sur un permis confisqué.
- Procédure de libération (*Release*) avec génération automatique d'une demande de déblocage après règlement des amendes.

---

## 🔐 Authentification et sécurité

- **Contrôle d'accès par session** : Suivi de l'utilisateur connecté via `clsGlobal.CurrentUser`.
- **Intégrité des données** : Toutes les requêtes SQL sont paramétrées (`@Param`) afin de bloquer les attaques par injection SQL.
- **Traçabilité** : Chaque permis, test et opération est lié à l'identifiant de l'agent qui a créé ou validé l'action (`CreatedByUserID`).

---

## ⚙️ Paramétrages du système

L'administrateur peut configurer dynamiquement les paramètres de l'institution sans toucher au code source :
- 💵 **Gestion des types de demandes** (*Manage Application Types*) : Titres et tarifs des démarches.
- 📝 **Gestion des types d'examens** (*Manage Test Types*) : Titres, descriptions et tarifs des examens.
- 🚗 **Classes de permis** (*License Classes*) : Âge minimum, durée de validité et frais associés.

---

## 🧑💻 Auteur

👨💻 **Développeur** – *Projet DVLD (Driving & Vehicle Licensing Department)*  
- **Email** : (maroaunebakrim538@gmail.com)

---

## 📂 Clonage et exécution

```bash
# 1. Cloner le dépôt
git clone https://github.com/votre-utilisateur/DVLD-Project.git
cd DVLD-Project

# 2. Configurer la base de données SQL Server
# - Exécuter le script SQL fourni dans SQL Server Management Studio (SSMS)
# - Mettre à jour la chaîne de connexion dans :
#   Project/DVLD_DataAccess/clsDataAccessSettings.cs

# 3. Ouvrir la solution dans Visual Studio
#   Ouvrir Project/DVLD/DVLD.sln

# 4. Compiler et lancer l'application (F5)
```
