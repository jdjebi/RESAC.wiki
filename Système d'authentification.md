# Système de d'authentification

L'authentification d'un utilisateur est basée sur l'utilisation d'une simple API de connexion `backend\login`. L'authentification d'un utilisateur est gérée par le controller ` App\Http\Controllers\Backend\Auth\AuthController@login`  et se fait en deux deux étapes :

1. **L'authentification**
   
   Elle permet de vérifier les identifiants de connexion. Elle est assurée par la fonction static globale `Resac\authenticate` du scripts`src\services\auth\auth2.php`(
   
   Exploite la fonction `Illuminate\Support\Facades\Auth::attempt`` de Laravel). Les identifiants de connexion utilisés sont: une adresse E-mail et un mot de passe. Si les identifiants sont érronés, le controller retourne des données évidentes indiquant l'échec de l'authentification au format JSON, sinon on passe à l'étape suivante.

2. **La connexion**
   
   Elle permet de déclencher le processus d'ouverture d'une session utilisateur. Elle est assurée par le fonction globale `Resac\login`du scripts`src\services\auth\auth2.php`. Cette dernière exploite la fonction `Illuminate\Support\Facades\Auth::login`` de Laravel ce qui permet d'assurer la **conservasion de session**.
