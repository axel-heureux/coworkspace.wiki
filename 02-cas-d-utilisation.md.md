# 02. Diagramme et Cas d'Utilisation

## 1. Diagramme de Cas d'Utilisation (Mermaid)

<img width="4352" height="8192" alt="CoWorkSpace Reservation Ecosystem-2026-11-26-114243" src="https://github.com/user-attachments/assets/43335afd-15c4-4f61-93cf-366c9c3a4dd5" />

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