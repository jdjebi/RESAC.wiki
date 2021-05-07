Le guide du développeur a pour objectif de standariser les pratiques de l'ensemble des développeurs de RESAC au travers de la compréhension de la structure actuelle du projet. Il s'agit simplement d'un ensemble de recommandations, vous pouvez très bien adopter l'approche qui vous convient. Cependant, si celle-ci n'est pas en accord avec la direction des sources du projet alors des corrections devront d'être effectuée.

*Si vous ne possédez pas de d'installation de RESAC, veuillez consulter du [guide d'installation](https://github.com/jdjebi/RESAC/wiki/Guide-d'installation)*.

Le guide abordera points suivant :

* Fichiers statiques
* Templates
* Controllers
* Routes
* Middlewares
* Gestion des titres de pages
* *Models*

## Fichiers statiques

Les fichiers statiques (image, css, js, manifest, police) sont stockés dans le dossier `public/assets`. Si vous souhaitez ajouter des fichiers statiques, ajoutez les selon votre organisation dans le dossier `public/assets/addons` sinon vous pouvez utiliser l'arborescence local mais en la respectant et en regroupant vos fichiers spécifiques dans des dossiers. 

Dans la pratique vous disposez de plusieurs helpers pour charger les fichiers statiques :

```
asset('<path>') # Helper fournit par Laravel

cdn_asset('<path>') # Retourne l'url pointant sur le serveur cdn s'il est activé sinon retourne l'url fournit par `asset`

web_asset('<path>','<url>') # Retourne l'url précisée en production ou l'url fournit par `asset('<path>')` en local
```

## Templates

Les templates de l'applications principales se trouvent dans le dossier `ressources/views/app` et ceux de l'administration dans le dossier `ressources/views/admin`

Si vous voulez créer un template pour l'application principale, assurer vous de respecter cette structure :

```blade
@extends('app.page')

@section('extras_style')
  {{-- Pour les styles ou scripts spécifique à la page à inclure dans la balise <head> --}}
@endsection

@section('content')
  {{-- Contenu de la balise <body> --}}
@endsection

@section('scripts')
  {{-- Pour scripts spécifique à la page à inclure en fin de la balise <body> --}}
@endsection
```

*NB: Nous vous recommandons de créer un dossier pour contenir votre template et ses partitions*

## Controllers

Ceci est un exemple de controller pour l'affichage d'une page :

```php
<?php

namespace App\Http\Controllers;

use App\Http\Controllers\Controller;

class PageController extends Controller
{

    public function page()
    {

      $user =  UserAuth();

      $title = "Titre page"; // Optionel

      return view('app.page',[
        '$user' => $user,
        '$title' => $title, // Optionel
      ]);

    }

}

?>
```

## Routes

Structure générale des routes :

```php
<?php

Route::middleware("guest")->group(function(){
 // Uniquement pour les utilisateurs non connectés
});

/* Application */
Route::middleware("auth")->group(function(){
 // Uniquement pour les utilisateurs connectés
});

Route::get('/deconnexion','AuthController@logout')->name('logout'); // Toujours accéssible

/* Administration */
Route::namespace('admin')->group(function () {
  Route::name('admin.')->group(function () {
    Route::middleware('admin.login')->group(function (){
      // Uniquement pour les administrateurs
    });
  });
});
```

***

*Le guide est toujours en cours de rédaction cependant toutes remarques ou suggestions sont les biens venues*

## Middlewares

Ajoutez les middlewares que vous souhaitez créer dans un dossier `app\Http\Middleware\Resac\extension`. Après validation de ces derniers ils seront intégrés aux dossiers principaux.

## Gestion des titres de pages

Le code de gestion des titres de page est le suivant:
``` blade
<title>
      @if(isset($title))
        {{ $title }}
      @elseif(isset($title2))
        RESAC - {{ $title2 }}
      @else
        RESAC
      @endif
</title>
```
Par défaut le titre de toutes les pages est RESAC.
``` php
return view("app.page",[]); // Le titre sera "RESAC"
``` 

Pour avoir un titre personnaliser envoyez à la vue une clée `$title`.
``` php
return view("app.page",['title' => "Ma page",]); // Le titre sera "Ma page"
``` 

Pour avoir un titre RESAC - <titre page> envoyez à la vue une clée `$title2`.
``` php
return view("app.page",['title2' => "Ma page",]); // Le titre sera "RESAC - Ma page"
``` 

## Models

Ajoutez les middlewares que vous souhaitez créer dans un dossier `app\Models\extention`. Après validation de ces derniers ils seront intégrés au dossier `app\Models`.