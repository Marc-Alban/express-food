# 🍔 Express Food

![UML](https://img.shields.io/badge/UML-Conception-000000?style=for-the-badge)

> Projet de **conception technique** d'une application de livraison de repas : modélisation UML complète (contexte, cas d'utilisation, séquences, classes) et modèle physique de données MySQL.

> ⚠️ Ce dépôt est un **projet de conception** : il ne contient pas d'application exécutable, mais les livrables d'architecture et le schéma de base de données.

## 📦 Livrables

### Diagrammes globaux

| Fichier | Contenu |
|---|---|
| `P4_01_Diagramme Contexte ExpressFood.pdf` | Diagramme de contexte : l'application et ses acteurs (client, livreur, chef cuisinier, administrateur) |
| `P4_02_Diagramme Package ExpressFood.pdf` | Organisation en packages des modules de l'application |
| `P4_05_Diagramme de Classe ExpressFood.pdf` | Diagramme de classes : entités métier et leurs relations |
| `P4_06_Diagramme Model Physique De Donnees.pdf` | MPD : tables, clés primaires et étrangères |
| `P4_07_expressfood.sql` | Script de création de la base et jeu de données de démonstration |

### Diagrammes de cas d'utilisation (`P4_03_Diagramme de cas d'utilisation/`)

| Fichier | Contenu |
|---|---|
| `P4_03_Diagramme cas d'utilisation Ajout un plat.pdf` | Un chef cuisinier ajoute un plat à la carte |
| `P4_03_Diagramme cas d'utilisation Création commande.pdf` | Un client crée une commande |
| `P4_03_Diagramme cas d'utilisation Livraison d'une commande.pdf` | Un livreur prend en charge et livre une commande |

### Diagrammes de séquence (`P4_04_Diagramme de séquence/`)

| Fichier | Contenu |
|---|---|
| `P4_04_Diagramme de séquence Ajout un plat.pdf` | Scénario détaillé de l'ajout d'un plat |
| `P4_04_Diagramme de séquence Création commande.pdf` | Scénario détaillé de la création d'une commande |
| `P4_04_Diagramme de séquence Livraison d'une commande.pdf` | Scénario détaillé de la livraison d'une commande |

## 🗄️ Modèle de données

Le MPD complet est dans `P4_06_Diagramme Model Physique De Donnees.pdf`. Vue d'ensemble des 8 tables :

- `utilisateur` — comptes (client, administrateur, livreur, chef cuisinier) ;
- `adresse` + `clientadresse` — adresses et rattachement aux clients ;
- `plat` — plats proposés (description, type, prix, plat du jour) ;
- `utilisateurplat` — association plats / chefs cuisiniers (stock) ;
- `commande` — commandes (dates, statut, paiement) ;
- `commandeplat` — lignes de commande (quantités) ;
- `informationlivreur` — position et statut temps réel des livreurs.

## 🚀 Importer la base

```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS expressfood CHARACTER SET utf8"
mysql -u root -p expressfood < P4_07_expressfood.sql
```

Le script crée les 8 tables et insère un jeu de données de démonstration (comptes de test, plats, commandes). Les mots de passe des comptes de démonstration sont stockés hachés (bcrypt).
