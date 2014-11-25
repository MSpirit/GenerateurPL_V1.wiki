I] Le stockage des données.

Les données se trouvent dans une base de données PostgreSQL.
URL pour mon poste : [PostgreSQL_mon_ip](http://172.16.99.2/phppgadmin/)
Les données que nous utilisons sont stockés dans le schéma de données "radio_libre"

II]L'architecture de l'application

Notre projet se nomme GenerateurPL_V1 et permet de générer une playlist en fonction des besoins de l'utilisateur.
Notre programme est divisé en 3 packages (creationfichier, database et modules)
Le module creationfichier permet de créer un fichier selon le format choisi par l'utilisateur (M3U, XSPF ou PLS).
Le module database regroupe toutes les infos concernant la connexion à la base de données ainsi que les identifiants permettant de ce connecter au serveur. Il y a aussi dans ce module la récupération essentiel des données pour ensuite créer la playlist.
Le module modules regroupe les différentes fonctions nécessaire à la réalisation de la playlist ainsi que tous les arguments (principaux ou optionnels).

Lorsque l'utilisateur a saisit les différentes valeurs, on va d'abord vérifier l'argument DureePlaylist dans le fichier main qui se nomme initiation.py.
La fonction de vérification du temps se nomme verification_du_temps() et se trouve dans le fichier fonctions.py.
Dans cette fonction on vérifie que l'entier saisit est positif sinon on affiche une erreur.

