# Système de rôles et permissions

*RESAC - version 6*

Le système de rôles et permissions de RESAC est basé sur le [**RBAC**](https://fr.wikipedia.org/wiki/Contr%C3%B4le_d'acc%C3%A8s_%C3%A0_base_de_r%C3%B4les)**, « Role-Based Access Control** » au travers du package [**Laravel-permission v3**](https://spatie.be/docs/laravel-permission/v3/introduction) qui est très simple d'utilisation. Ce dernier implémente une version simple du RBAC mais garantit quand même une grande flexibilité dans la gestion des accès aux pages et ressources de RESAC. Nous vous recommandons la lecture des ressources suivantes pour une meilleur compréhension de la suite:

- [RBAC - Contrôle d'accès à base de rôles — Wikipédia](https://fr.wikipedia.org/wiki/Contr%C3%B4le_d'acc%C3%A8s_%C3%A0_base_de_r%C3%B4les)
  
- [Spatie - Laravel-permission(v3)](https://spatie.be/docs/laravel-permission/v3/introduction)
  
- [Article - Le Role Based Access Control](https://www.synbioz.com/blog/tech/role-based-access-control)
  

## Rôles et permissions

Avant tout il faut préciser que les rôles et permissions dans RESAC peuvent être intégré ou pour être les plus précis intégré de façon dynamique c'est à dire qu'il ne font pas partie du système de la plateforme dès le départ mais sont intégrés via un seeding dans la base de données et que d'autres peuvent être ajoutés et configuré via une interface graphique dans la l'administration de la module utilisateurs section "Rôles et permissions" d'où la flexibilité offerte par Laravel-permission. En d'autres termes les rôles et permissions utilisés dans RESAC sont créés <u>manuellement</u> (via une interface) ou <u>dynamiquement</u> (via un seeding). Toutefois les rôles et permissions créés via le seeder `database\seeds\RoleSeeder.php` sont les rôles **par défaut de RESAC et doivent obligatoirement existés pour le bon fonctionnement de la plateforme(Leur non existance entrainera des erreurs PHP !)**. Ce dernier est basé sur la classe `app\RESAC\Core\Security\RolesFactory.php`qui fournit l'ensemble des rôles et permissions par défaut. Ceci dit, nous pouvons passer à une description plus détailler des rôles par défauts.

**NB:** Dans la version actuelle, les permissions ne concernent que les intéractions qui ont lieu dans l'administration et être un superutilisateur est un rôle mais pas un modèle de rôle ! (Explication dans la section Rôles).

### Rôles

Dans RESAC un rôle est un modèle qui regroupe un certain nombre de permissions et qui est directement attaché à un utilisateur de plus un utilisateur peut posséder plusieurs rôles.

```php
$user1->assignRole('admin');
$user2->assignRole('admin member');
```

**NB:** Dans la version actuelle, seule les utilisateurs étant membre de l'équipe (`$user->is_staff == true`) peuvent accéder à l'administration. Le modèle des rôles ne tient pas compte de cette notion mais celle-ci est à retenir ! En effet un utilisateur peut avoir un rôle d'administrateur sans être de l'équipe et donc ne peut pas accéder à l'administration. Cette méthode permet de controller l'accès à l'administration sans passer par les rôles qui eux regroupent les permissions d'où il ne serai possible d'empêcher un utilisateur en particulier d'accéder à l'administration même c'est un administrateur !

### Les rôles par défaut

| Rôle | Alias | Description | Permissions(admin) |
| --- | --- | --- | --- |
| Admin | admin | Gère l'ensemble des ressources de la plateforme et s'occupe de l'attribution des rôles et du statut équipe des utilisateurs | post-manage; user-manage; news-manage |
| Dev | developer | Gère les fonctionnalités technique de la plateforme | dev-tools-access; news-manage |
| Membre | member | Simple utilisateur de RESAC utilisant |     |
| Modérateur | moderator | Gère les publications | post-manage |
| <mark>Super</mark> <mark>admin</mark> | superadmin | Utilisateur maître (Détails ci-dessous) | Possède toutes les permissions |

*Admin = Administrateur*

*Superadmin = Super administrateur*

*Dev = Développeur*

### Détails de certain rôles

Il s'agit des spécificités liées à chaque rôle dans le système actuel.

#### Les membres

Les membres sont des utilisateurs qui se sont inscris sur R1ESAC. Ces derniers ne sont pas concernés par les permissions comme précisé plus haut.

#### Les modérateurs

Les modérateurs sont les utilisateurs qui ont pour mission de gérer les pulications. Ce sont eux qui intéragissent avec le système de publication du point de vue de la gestion. C'est à dire qi'il gère le certification, la publication, le blocage et le déblocage, l'archivage des publications. Toutes ces fonctionnalités sont accéssibles via la permission post-manage qui est spécifique aux modérateurs.

#### Les administrateurs

Les administrateurs sonts les utilisateurs qui assurent en plus de la gestion globale de la RESAC la répartition des rôles. Par ailleurs un administrateur ne peut pas supprimer un autre administrateur ni nommer un utilisateur comme super administrateur ou administrateur mais il peut assurer la gestion du status équipe de tous les utilisateurs sauf le super administrateu (y compris pour ses permissions). En outre, la manipulation des rôles et permissions c'est à dire la création de rôles et permissions ne lui sont pas permises.

#### Le super administrareur

Le super administrateur est un rôle très spéciale. En réalité ce n'est pas un rôle au sens de Laravel-permission(Il ne possède pas de modèlme) mais un état. En effet, un super administratreur est un utilisateur dd'équipe dont attribut **"is_admin" est à true**. C'est le premier utilisateur de la plateforme. Il est le seule à pouvoir nommer et supprimer les administrateurs et à créer les rôles et permissions. Ainsi, il n'est pas soumis aux règles liés aux systèmes de roles et permissions. Par ailleurs, c'est un concept qui pris en charge par Laravel-permission.

#### Hiérachie des autres

1. Super administrateur
  
2. Administrateur
  
3. Développeur
  
4. Modérateur
  
5. Membre
  
6. Autre
  

## Permissions

Les permissions sont des actions qu'un utilisateur ayant accès l'administration peut éffectuer. Elles permettent aussi qui controller l'accès à certaines pages ou ressources. Dans RESAC, la nomenclature des permissions est très importante, elle permet de catégoriser les permissions. En effet, Laravel-permission ne permet pas de controller la catégorisation des rôles d'où la néccéssité de les distinguer à partir de leur nom.

### Nomenclature

Le format du nom d'une permission est le suivant `<categorie-permission>-action`

**Catégorie permission** désigne désigne le module concerné par la permission.

**Action** désigne l'action éffectuée.

### Liste des permissions

| Alias | Nom | Description |
| --- | --- | --- |
| dev-tools-access | Accès outils développeur | Création de notifications; Manipulation de l'index de recherche; Manipulation des mlessages flash |
| news-manage | Gestion des nouveautés | Créer, modifier, affichage, suppression des nouveautés |
| post-manage | Gestion des publications | Autorise la gestion des publications et l'interaction avec le système de publicaton |
| user-manage | Gestion des utilisateurs | Autorise la suppression des membres et modérateurs et la manipulation des rôles (Attribution du rôle administrateur est réservé au super admin) |

## Accéssiblité des modules de l'administration

Avant-tout pour accéder l'adminitration il faut posséder le statut équipe.

### Module des publications

Pour accéder à ce module faut la permission `post-manage`.

### Module des utilisateurs

#### Membres

Pour accéder à ce module il faut la permission `user-manage`.

Pour modifier le statut équipe et les rôles il faut être administrateur et seul le super admin peut modifier le statut super admin et attribuer le rôle administrateur.

Pour supprimer un membre/modérateur il faut au moins le niveau d'un administrateur ou être un administrateur/super utilisateur et pour supprimer un administrateur if faut être un super administrateur. La supression d'un super administrateur se fait directement depuis la base de donnée.

#### Rôles et permissions

Il faut le rôle super administrateur pour accéder à cette section

### Module extras

#### Nouveautés

L'accès à ce module requiert la permission `news-manage`.

### Module Outils développeur

Il faut la permission `dev-tools-access` pour accéder à ce module.