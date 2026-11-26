# 🚀 Bienvenue sur le Wiki du Projet CoWork'Space

Bienvenue sur la documentation officielle du projet **CoWork'Space**. Ce wiki regroupe l'ensemble des documents de conception, les choix d'architecture, la modélisation des données ainsi que les plans de tests pour le MVP.

---

## 📌 Sommaire Général

Cliquez sur l'un des liens ci-dessous pour accéder directement à la section souhaitée :

### 1. 🏗️ [Architecture et Choix Techniques](./01-architecture-et-choix-techniques.md)
* **Présentation de la Stack :** Backend Symfony 7, Frontend React SPA, MySQL & Doctrine ORM.
* **Justification du projet solo :** Pourquoi Symfony a été choisi pour accélérer le développement en 2 semaines par rapport à du PHP natif.
* **Sécurité & Packages :** Utilisation des composants JWT, Mailer et Serializer.

### 2. 📊 [Diagramme et Cas d'Utilisation](./02-cas-d-utilisation.md)
* **Diagramme Mermaid :** Représentation visuelle des interactions utilisateurs et système.
* **Détail des Use Cases :** Modules d'authentification, de visualisation interactive, de réservation et d'administration.

### 3. 🗄️ [Modèle de Données (MCD / MLD)](./03-modele-de-donnees.md)
* **Structure Logique (MLD) :** Relations entre utilisateurs, espaces, équipements et réservations.
* **Dictionnaire de Données :** Description détaillée des tables, types de champs et contraintes.

### 4. 🧪 [Scénarios et Plans de Tests](./04-scenarios-de-tests.md)
* **Logiciel & Qualité :** Périmètre des tests unitaires sur la logique métier critique.
* **Parcours Utilisateur (End-to-End) :** Documentation détaillée du scénario *Inscription $\rightarrow$ Validation Admin $\rightarrow$ Connexion $\rightarrow$ Réservation*.

---

## 💻 Code Source & Guide d'Installation

Pour installer et exécuter l'application localement, consultez les instructions détaillées sur la page principale du dépôt :
👉 **[Accéder au README principal du projet](..//blob/main/README.md)**