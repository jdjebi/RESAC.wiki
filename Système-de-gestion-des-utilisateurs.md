# Système de gestion des utilisateurs

## Introduction

Le système de gestion des utilisateurs permet de gérer l'ensemble des utilisateurs de RESAC de la création du compte jusqu'à sa suppression. Il comprend:

- [Un module de création de comptes](https://github.com/jdjebi/RESAC/wiki/Syst%C3%A8me-de-gestion-des-utilisateurs#module-de-cr%C3%A9ation-de-comptes)

- [Un système d'authentification](https://github.com/jdjebi/RESAC/wiki/Système-d'authentification)

- [Un système de rôles et permission](https://github.com/jdjebi/RESAC/wiki/Système-de-rôles-et-permissions)

Ce wiki concerne principalement les éléments de base liés à un utilisateur dont le module de création de compte.

## Types d'utilisateur

RESAC compte deux groupes d'utilisateurs, les membres de l'équipes et les membres ordinaires. Les membres de l'équipe sont des utilisateurs qui ont la possibilité d'accéder aux ressources de l'administration tandis que les l'autres ne le peuvent pas:

- **Membres ordinaire**
  
  - **Visiteur**
    
    C'est l'utilisateur non inscris.
  
  - **Membre**
    
    C'est l'utilisateur inscris.

- **Membres de l'équipe**
  
  - **Modédrateur**
    
    Gère les utilisateurs et les publications.
  
  - **Développeur**
    
    Gère la partie technique de RESAC.
  
  - **Administrateur**
    
    Gère la plateforme dans son ensemble.
  
  - **Super Administrateur**
    
    Controle la plateforme totalement.

## Module de création de comptes

## Modèle utilisateur

Ci-dessous la tableau du modèle utilisateur:

| Attributs                      | Type                     | Valeur par défaut | Description                                |
| ------------------------------ | ------------------------ | ----------------- | ------------------------------------------ |
| id                             | bigint                   | None              | Identifiant                                |
| <u>*username*</u>              | varchar                  | NULL              | Nom utilisateur [Laravel]                  |
| nom                            | varchar                  | NULL              | Nom de famille de l'utilisateur            |
| prenom                         | varchar                  | NULL              | Prenoms de l'utilisateur                   |
| email                          | varchar                  | NULL              | Adresse E-mail de l'utilisateur            |
| pays                           | varchar                  | NULL              | Pays de l'utilisateur                      |
| numero                         | varchar                  | NULL              | Numéro de l'utilisateur                    |
| password                       | varchar                  | NULL              | Mot de passe de l'utilisateur [Laravel]    |
| <u>*active*</u>                | tinyint                  | 0                 | indice d'activation de compte              |
| date_inscription               | datetime                 | CURRENT_TIMESTAMP | Date d'inscription                         |
| ville                          | varchar                  | NULL              | Ville courante de l'utilisateur            |
| commune                        | varchar                  | NULL              | Ville courante de l'utilisateur            |
| promo1                         | varchar                  | NULL              | Année de début au LCA                      |
| promo2                         | varchar                  | NULL              | Année de fin au LCA                        |
| emploi                         | varchar                  | NULL              | Emploi courant                             |
| universite                     | varchar                  | NULL              | Université courante                        |
| **is_staff**                   | <mark>**tinyint**</mark> | 0                 | indice d'accès à l'administration          |
| staff_role                     | varchar                  | member            | label de rôle de l'utilisateur             |
| **<mark>is_superadmin</mark>** | **<mark>tinyint</mark>** | 0                 | indice de compte super administrateur      |
| remember_token                 | varchar                  | varchar           | Token de conservasion de session [Laravel] |
| created_at                     | timestamp                | NULL              | Date de création du modèle [Laravel]       |
| updated_at                     | timestamp                | NULL              | Date de mise à jour de compte [Laravel]    |
| version                        | int                      | <mark>3</mark>    | Version du compte                          |
| photo                          | varchar                  | NULL              | Photo de l'ulisateur                       |

Les attributs <u>*username*</u> et *<u>active</u>* ne sont pas utilisés pour l'instant. En particulier, l'attribut active n'est pas utilisé car RESAC ne dispose pas encore d'une système d'activation de compte.

## Versionnage des comptes

Le versionnage des comptes permet d'appliquer une mise à jour sur le compte d'utilisateur lors d'une connexion si la version de son compte est inférieure à celle du système.

## Version 3

- Ajout de rôle membre si l'utilisateur n'a pas de rôle

## Version 2

- Mise à jour de hashage du mot de passe. Migration vers le hashage proposé par Laravel.

La constante de versionnage se trouvent dans le `app\Resac\Defines.php` fichier. Elle utilisée lors de l'inscription du premier utilisateur pour lui donner la version courante.
