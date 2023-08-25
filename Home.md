# Gestionnaire de mot de passe
Le but de ce projet est de mettre en place des tests ainsi qu'une pipeline CI/CD sur un mini projet.

Le mini-projet est une application faite avec Flask qui permet de générer un mot de passe selon des paramètres, comme la longueur et si il contient des caractères ambigu (I et l, 0 et O).

## Les tests
* Unitaires (boite blanche)
    - Gérer les entrées et les sorties des fonctions (p.ex. contrôle que la longueur soit celle en entrée)
* Intégration
    - Avoir une Api Flask et un front end qui communique
* Fonctionnels (boite noire)
    - S'assurer qu'un mot de passe est bien affiché dans la vue lors de l'appel de la fonction de génération
* Régression
    - Mise en place de Log avec les paramètres et le temps
* Performance
    - Tester le temps d'exécution (Si le random du mdp prend trop de temps)

## Pipeline CI/CD
1. Test de l’application
2. Analyse du code via SonarQube:
• Spécification d’un objectif de qualité. Indiquez pourquoi l’objectif
que vous spécifiez est réaliste, s’il est atteint, et sinon pourquoi il
n’est pas atteint.
• Spécification d’un objectif de coverage. Indiquez pourquoi l’objectif
que vous spécifiez est réaliste, s’il est atteint, et sinon pourquoi il
n’est pas atteint.
3. Packaging de l’app (Python -> Wheel, Nodejs -> package npm, etc.)
4. Création d’une image Docker

Pour le déploiement, vous pourrez simplement tester manuellement votre image
Docker. Le déploiement automatique dans la CI/CD est en bonus.
## Autre

Installer et configurer le Runner dans la VM. SonarQube devra être installé et exécuté sur votre VM.
