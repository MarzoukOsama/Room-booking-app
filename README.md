# Room-booking-app
Application web de réservation de salles développée avec Flask. Interface utilisateur responsive utilisant Bootstrap, architecture MVC, et tableau de bord analytique interactif intégrant Plotly pour la visualisation des données de réservation

SYSTÈME DE RÉSERVATION DE SALLES (PROJET DÉMO)


L'application web est construite avec le framework Python Flask 
ainsi qu'une base de données SQLite3. Elle dispose d'un système 
d'authentification de base car les réservations doivent être 
effectuées avec une authentification. 

Un compte administrateur est créé par défaut :
- Nom d'utilisateur : admin
- Mot de passe : admin

L'administrateur a accès à la manipulation directe des équipes 
et des utilisateurs.



PRÉREQUIS


1. Python 3.6 ou supérieur
   Recommandé : Anaconda (https://anaconda.org/anaconda/python)

2. SQLite3 (généralement inclus avec Python sur Windows)
   Téléchargement : http://www.sqlite.org/download.html

3. Navigateur SQLite recommandé
   DB Browser for SQLite : http://sqlitebrowser.org/



CONFIGURATION


1. Installer Flask et les packages nécessaires
   Ouvrez l'invite de commande (CMD) ou PowerShell et exécutez :

   pip install flask
   pip install flask-wtf
   pip install flask-sqlalchemy
   pip install flask-migrate
   pip install flask-login


2. Définir le projet
   Sur Windows (CMD) :
   
   set FLASK_APP=lab2.py

   Sur Windows (PowerShell) :
   
   $env:FLASK_APP = "lab2.py"


3. Initialiser la base de données
   
   flask db init



MIGRATION DES DONNÉES


1. Exécuter la commande de migration depuis le répertoire 
   du projet pour créer les tables :
   
   flask db upgrade


2. Remplir la base de données avec des données de test 
   (si elle n'a pas été remplie après la migration) :
   
   python populate.py


EXÉCUTION


1. Lancer l'application Flask depuis le répertoire du projet
   (elle s'exécutera sur localhost) :
   
   flask run


2. Ouvrir l'application dans le navigateur :
   
   http://127.0.0.1:5000/



NOTES IMPORTANTES POUR WINDOWS


- Si vous utilisez l'invite de commande (CMD), utilisez "set" 
  pour définir les variables d'environnement.

- Si vous utilisez PowerShell, utilisez "$env:" pour définir 
  les variables d'environnement.

- Pour vérifier que Flask est bien installé :
  
  python -c "import flask; print(flask.__version__)"

- Si vous rencontrez des problèmes de permissions, exécutez 
  votre terminal en tant qu'administrateur.


=============================================================
FIN DU README
=============================================================
