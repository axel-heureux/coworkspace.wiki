# 02. Diagramme et Cas d'Utilisation

## 1. Diagramme de Cas d'Utilisation (Mermaid)

```mermaid
graph LR
    %% Définition des acteurs
    subgraph Acteurs
        U[Membre / Utilisateur]
        A[Administrateur]
        S[Système / Worker Email]
    end

    %% Définition du système CoWork'Space
    subgraph CoWorkSpace_System["CoWork'Space MVP"]
        
        %% Module Authentification & Profil
        subgraph Auth_Module["Authentification & Profil"]
            UC1(("S'inscrire & Valider Email"))
            UC2(("S'authentifier (JWT)"))
            UC3(("Gérer son profil"))
        end

        %% Module Espaces & Visualisation
        subgraph View_Module["Visualisation & Consultation"]
            UC4(("Consulter le plan & statut des salles"))
            UC5(("Filtrer les espaces (type, équipements)"))
        end

        %% Module Réservation
        subgraph Booking_Module["Gestion des Réservations"]
            UC6(("Réserver un espace (ponctuelle / récurrente)"))
            UC7(("Modifier / Annuler une réservation"))
        end

        %% Module Administration
        subgraph Admin_Module["Administration"]
            UC9(("Valider manuellement les membres"))
            UC10(("Gérer les espaces & équipements (CRUD)"))
            UC11(("Consulter le Dashboard & Taux d'occup."))
        end

        %% Module Notifications
        subgraph Notif_Module["Notifications"]
            UC12(("Envoyer emails (confirmation, rappel, annulation)"))
        end

    end

    %% Relations Acteur Membre
    U --> UC1
    U --> UC2
    U --> UC3
    U --> UC4
    U --> UC5
    U --> UC6
    U --> UC7

    %% Relations Acteur Administrateur
    A --> UC2
    A --> UC9
    A --> UC10
    A --> UC11

    %% Relations Système / Emails
    S --> UC12

    %% Inclusions & Extensions
    UC1 ..> UC12
    UC6 ..> UC12
    UC7 ..> UC12
    UC1 ..> UC9
```

---

## 2. Description des Cas d'Utilisation

### Module Authentification & Profil
* **UC1 - S'inscrire & Valider Email :** Un visiteur crée un compte. Un email de validation est envoyé automatiquement. L'accès complet nécessite la validation par un administrateur.
* **UC2 - S'authentifier :** Le membre ou l'administrateur se connecte et reçoit un token JWT.
* **UC3 - Gérer son profil :** L'utilisateur modifie ses informations personnelles (nom, prénom, téléphone, photo) et peut demander la réinitialisation de son mot de passe.

### Module Visualisation
* **UC4 - Plan & Statut :** Visualisation interactive des espaces (50 postes openspace, 4 salles de réunion) avec code couleur selon la disponibilité actuelle.
* **UC5 - Filtrer les espaces :** Recherche par capacité, équipements disponibles (vidéoprojecteur, whiteboard, etc.) ou type d'espace.

### Module Réservation
* **UC6 - Créer une réservation :** Choix d'un créneau ponctuel ou récurrent (ex: tous les mardis matin). Déclaration d'événement privé ou public.
* **UC7 - Modifier / Annuler :** Modification des dates/créneaux d'une réservation active ou annulation.
* **UC8 - Export PDF :** Téléchargement d'un récapitulatif PDF des réservations passées et à venir.

### Module Administration
* **UC9 - Validation des membres :** L'administrateur valide ou refuse manuellement les inscriptions.
* **UC10 - CRUD Espaces :** Ajout, modification, suppression des postes, salles et leurs équipements associés.
* **UC11 - Dashboard :** Visualisation des statistiques clés (réservations du jour, taux d'occupation hebdomadaire).