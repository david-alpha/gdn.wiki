Dans un premier:ier temps, penser à démarrer soit : 
* WAMP
* Easyphp
* MAMP pour les MAC

Ouvrer un CMD et placer vous dans le répertoire souhaité, puis taper les commandes suivantes dans le calme en répondant aux questions.

symfony new grc –full

Modification du fichier.env

symfony console doctrine:database:create

symfony console make:user

symfony console make:auth

symfony console make:registration-form

symfony server:start –d

symfony console make:migration

symfony console doctrine:migrations:migrate

