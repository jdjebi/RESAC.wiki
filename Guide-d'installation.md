# Guide d'installation

## 🏁 Pré-requis

Consulter la page de la [Généralité](https://github.com/jdjebi/RESAC/wiki) pour avoir une idée générale de son fonctionnement est des technologies utilisées.

Pour installer RESAC il est impératif d'avoir:

* Un environnement de dévéloppement PHP intégrant:
  * Un SBGD MySQL
  * PHP >= 7.2.5

* [Composer](https://getcomposer.org/) - Pour la gestion des dépendences PHP

* [NodeJS](https://nodejs.org/en/) - Pour le serveur CDN

**NB: Nous récommandons l'utilisation de [Laragon](https://laragon.org/) (avec PhpMyAdmin) ou [WampServer](https://www.wampserver.com/) comme environnement de dévéloppement PHP.**

## Installation & configuration
1. Serveur PHP - RESAC 
2. Serveur CDN - RESAC CDN

Avanr tout, créer un dossier parent dans lequel se trouvera l'ensemble du projet.

```
mkdir RESAC
cd RESAC
```

### Serveur PHP - RESAC 

Placer vous dans le dossier parent du projet puis exécuter la commande
```
git clone https://github.com/jdjebi/RESAC.git
```
Une fois le téléchargement terminé, installer les depédances PHP
```
cd RESAC
composer install
```

#### Configuration de la base de données

1. Créer une base de données et importer y le fichier `database/local_database/db_v1.sql`

**En effet, pour des raisons de conformité entre les tables et les différentes branches du projet, vous ne devez absolument pas peupler votre base de données en utilisant la commande `php artisan migrate` avant d'avoir importer le fichier de la base de données.**
