# ✈️ Gestion d'aéroport — Symfony

> Application web de gestion d'un aéroport réalisée en **BTS SIO option SLAM**.

![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?logo=php&logoColor=white)
![Symfony](https://img.shields.io/badge/Symfony-7.2-000000?logo=symfony&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![Twig](https://img.shields.io/badge/Twig-templates-bacf29)

## ✨ Fonctionnalités

| Module | Description |
|---|---|
| 🛫 **Vols** | Création et gestion des vols |
| ✈️ **Avions & modèles** | Gestion de la flotte et des modèles d'avions |
| 🎫 **Réservations** | Réservation de places sur les vols |
| 🏖️ **Congés** | Demandes et suivi des congés du personnel |
| 👤 **Utilisateurs** | Inscription, connexion et gestion des comptes (Symfony Security) |

## 🏗️ Structure

```
src/
├── Controller/   # Avion, Vol, Modele, Reservation, Conges, Utilisateur, Security
├── Entity/       # Entités Doctrine
└── Repository/
templates/        # Vues Twig, un dossier par module
migrations/       # Migrations Doctrine
```

## 🚀 Installation

**Prérequis** : PHP 8.2+, Composer, MySQL, [Symfony CLI](https://symfony.com/download) (optionnel).

```bash
git clone https://github.com/mathis-semery/Gestion-Aeroport-Symfony.git
cd Gestion-Aeroport-Symfony
composer install

# Configurer la base dans .env.local, par exemple :
# DATABASE_URL="mysql://root:@127.0.0.1:3306/gestion_vol?serverVersion=8.0"

php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
symfony serve
```

## 🔗 Voir aussi

- [HSP-Symfony](https://github.com/mathis-semery/HSP-Symfony) : mon projet de fin de BTS en Symfony
- [Mon portfolio](https://mathis-semery.github.io/portFolio/)

---

👤 **Mathis Semery**, Bachelor Architecture Logicielle à l'ESGI
