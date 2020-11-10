# Système d'authentification

## Introduction

L'authentification d'un utilisateur est basée sur l'utilisation d'une simple API de connexion `backend\login`. L'authentification d'un utilisateur est gérée par le controlleur ` App\Http\Controllers\Backend\Auth\AuthController@login`  et se fait en deux étapes :

1. **L'authentification**
   
   Elle permet de vérifier les identifiants de connexion. Elle est assurée par la fonction static globale `Resac\authenticate` du scripts `src\services\auth\auth2.php`(Exploite la fonction `Illuminate\Support\Facades\Auth::attempt`de Laravel). Les identifiants de connexion utilisés sont: une adresse E-mail et un mot de passe. Si les identifiants sont érronés, le controller retourne des données évidentes indiquant l'échec de l'authentification au format JSON, sinon on passe à l'étape suivante.

2. **La connexion**
   
   Elle permet de déclencher le processus d'ouverture d'une session utilisateur. Elle est assurée par le fonction globale `Resac\login`du scripts`src\services\auth\auth2.php`. Cette dernière exploite la fonction `Illuminate\Support\Facades\Auth::login` de Laravel ce qui permet d'assurer la **conservasion de session**. Du côté de la vue, lorsque la connexion est réussie, on vérifie que l'url contient le paramètre `?redirect=<url>` et si oui alors on redirige l'utilisateur vers la valeur de `redirect` sinon on redirige vers la page des actualités.

**NB**: Il existe deux types de connexion, la connexion administrateur et la connexion membre. Ces dernières sont soumisent aux mêmes étapes mais diffèrent au niveau des urls. En effet, l'url utilisée pour la connexion à la l'administration est `backend\login\admin`.

## Les composants

En plus des outils de connexions, le système d'authentification possède les éléments suivant:

- La déconnexion

- La réinitilisation de mot de passe

- Les middlewares d'authentification

### Le déconnexion

la déconnexion se fait simplement via les éléments suivantes: 

- Application
  
  - Url:  `/deconnexion`
  
  - Controlleur:  `App\Http\Controllers\Backend\Auth\AuthController@logout`
  
  - Redirection: Page d'accueil

- Administration
  
  - Url: `/v1/admin/deconnexion`
  
  - Controlleur: `App\Http\Controllers\Backend\Auth\AuthController@admin_logout`
  
  - Redirection: Page d'accueil

Peu importe le type de déconnexion, la méthode utilisée sera `Resac\logout` qui n'est qu'une facade pour `Illuminate\Support\Facades\Auth::logout`

### La réinitialisation de mot de passe

Avant tout, la réinititialisation de mot de passe a été mise en place autour de celle fournit par Laravel. Par conséquent, tout le processe de gestion de réinitilisation est géré par Laravel suit les étapes suivantes:

- L'utilisateur envoie une demande de réinitialisation de son mot de passe à partir de son E-mail et ensuite un mail généré par Laravel contenant un lien de réinitialisation lui est envoyé:
  
  - URL:  `GET|POST /reinitialiser/mot-de-passe`
  
  - Controlleurs: `(GET) Backend\Auth\Password\ForgotPasswordController`, `(POST) Backend\Auth\Password\ValidatePasswordRequest`
  
  - Redirection: Page d'accueil

- Après avoir cliqué sur le lien de réinitialisation l'utilisateur est redirigé sur une page l'invitant à renseigner son nouveau mot de passe:
  
  - URL: `GET /password/reset/{token}` et `POST /password/reset`
  
  - Controlleurs: `(GET) Backend\Auth\Password\ResetPasswordController@get` et `(POST) Backend\Auth\Password\ResetPasswordController@post`
  
  - Redirection: Page d'accueil
