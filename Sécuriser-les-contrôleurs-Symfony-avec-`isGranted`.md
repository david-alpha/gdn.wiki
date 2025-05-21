# 🔐 Sécuriser les contrôleurs Symfony avec `isGranted`

Ce guide explique étape par étape comment mettre en place la sécurité dans un projet Symfony en utilisant le composant natif `isGranted`.

---

## ⚙️ Étape 1 : Installer le composant de sécurité Symfony

Assurez-vous que le composant `security-bundle` est installé :

```bash
composer require symfony/security-bundle

Étape 2 : Configurer le système de sécurité

Modifiez le fichier config/packages/security.yaml avec une configuration de base :

security:
    password_hashers:
        Symfony\Component\Security\Core\User\PasswordAuthenticatedUserInterface: 'auto'

    providers:
        users_in_memory: { memory: null }

    firewalls:
        dev:
            pattern: ^/(_(profiler|wdt)|css|images|js)/
            security: false

        main:
            lazy: true
            provider: users_in_memory
            form_login:
                login_path: login
                check_path: login
            logout:
                path: logout
                target: /

    access_control:
        - { path: ^/admin, roles: ROLE_ADMIN }
        - { path: ^/profile, roles: ROLE_USER }


Étape 4 : Définir les routes de connexion et de déconnexion

Dans config/routes.yaml, ajoutez :

login:
    path: /login
    controller: App\Controller\SecurityController::login

logout:
    path: /logout


Étape 5 : Restreindre l’accès avec isGranted

use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\Security\Http\Attribute\IsGranted;

class AdminController extends AbstractController
{
    #[IsGranted('ROLE_ADMIN')]
    public function dashboard(): Response
    {
        // Contenu réservé aux admins
    }
}

Étape 6 : Expressions complexes avec isGranted

Pour gérer des règles d’accès complexes :

use Symfony\Component\ExpressionLanguage\Expression;

#[IsGranted(new Expression('is_granted("ROLE_ADMIN") or user.isSuperAdmin()'))]
public function manage(): Response
{
    // Autorisé aux admins OU aux super-admins
}
