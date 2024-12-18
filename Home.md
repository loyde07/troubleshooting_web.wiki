Mayala-Luneko Loyde
Date : 18/12/2024 
Classe : 2TL1

# TROUBLESHOOTING WEB 

## Situation 1

### Identification de l'erreur 

Les requêtes faites par le client via la commande "links" ne sont pas acceptés : 
- links http://www.woodytoys.lab : 

![Capture d'écran 2024-12-18 202508](https://github.com/user-attachments/assets/b11d440c-9cc2-4ecb-938c-429e5ddf6848)

- links http://blog.woodytoys.lab : 

![Capture d'écran 2024-12-18 202450](https://github.com/user-attachments/assets/7ed8825d-e02f-4ad2-9c77-e5c5ed1b6701)

### Collecte des symptômes 

Lorsque l'on va dans le serveur web pour démarrer le service, celui ci indique une erreur : 
![Capture d'écran 2024-12-18 202014](https://github.com/user-attachments/assets/9d37f0a1-1544-4c93-ba96-24588de153df)

On analyse donc sa configuration : 

![Capture d'écran 2024-12-18 202107](https://github.com/user-attachments/assets/9a35975d-3357-4a50-af00-933b679263cd)

=> on comprend donc qu'il y a un souci car celui-ci indique une erreur 

Vus que l'affichage des sites depuis le post client à échouer, on regarde depuis le serveur web un moyen de les activer via la commande "2ensite" : 
![Capture d'écran 2024-12-18 203148](https://github.com/user-attachments/assets/d048bc67-d3ec-4f43-87af-266d615841c1)

=> on remarque en effet qu'il y a un souci vus que le résultat de la commande indique : 
"could not create /etc/apache2/sites-enabled/blog-woodytoys-lab.conf: No such file or directory" ou "could not create /etc/apache2/sites-enabled/www-woodytoys-lab.conf: No such file or directory" :  ce qui signifie que ce chemin d'accès du fichier contient un dossier qui n'existe pas encore.

### Description du problème

Lorsque l'on tape la commande "ls", on s'aperçoit qu'il y a un répertoire manquant. Un répertoire faisant partie du chemin d'accès pour accéder au fichier blog-woodytoys-lab.conf ou www-woodytoys-lab.conf. Il s'agit du répertoire : "sites-enabled". Ce répertoire contient des liens symboliques vers les fichiers de configuration des sites web définis dans sites-available et donc il y a que les sites avec des liens symboliques dans sites-enabled qui sont actifs et accessibles par le serveur.

![Capture d'écran 2024-12-18 204912](https://github.com/user-attachments/assets/3bb25525-c5ee-435f-8ac2-aa6abe093d86)

On remarque également que le répertoire "mods-enabled" manquent. Celui-ci contient des liens symboliques vers les fichiers de configuration des modules situés dans le répertoire mods-available servant à la configuration du serveurs apache. 

![Capture d'écran 2024-12-18 204912](https://github.com/user-attachments/assets/9df23fd1-da4b-4dca-8be1-14845efcfd41)


### Proposition de solutions 

La solution : 

- Créer les deux répertoires manquants (mods-enabled et sites-enabled) et les activer (activation via a2enmod mpm_prefork, a2enmod authz_core, a2enmod dir, a2enmod mime) : 

![Capture d'écran 2024-12-18 205310](https://github.com/user-attachments/assets/e1ae12bc-573e-44c3-bafe-2985eb77854b)

- Vérifier la configuration et activer les virtual host de www et blog (activation via a2ensite www-woodytoys-lab et a2ensite blog-woodytoys-lab) : 
![Capture d'écran 2024-12-18 205601](https://github.com/user-attachments/assets/0a6e7986-03c6-4b5c-8b31-5914cd3932c7)

=> On a active les sites via la commande "2ensite". On remarque donc que tout est ok. Cela dit, on voit que le  le virtual host du site blog est en écoute sur le port 8000. 

Pour faire une deuxième vérification, on utilise la commande "netstat -nltp" pour voir les port en écoute et on remarque bien qu'il y a le port 80 et le port 8000 


![Capture d'écran 2024-12-18 205655](https://github.com/user-attachments/assets/9b9a6752-b94e-4c75-ba66-fc8de62a36bf)

On a deux solutions face à cela : 

- soit on change le numéro de port (on le change au niveau du virtualHost tout en haut) dans le fichier /etc/apache2/sites-enabled/blog-woodytoys-lab.conf : 
![Capture d'écran 2024-12-18 210041](https://github.com/user-attachments/assets/3dad2b3e-6abc-480b-a940-7f9ccd29b87f)
- soit on laisse le port ainsi et depuis le client on affiche le site de cette façon
links http://blog.woodytoys.lab:8000, en rajoutant le numéro de port à la fin 

Peu importe le choix, le résultat sera le même : 

![Capture d'écran 2024-12-18 210220](https://github.com/user-attachments/assets/3d936d08-c2ee-4e52-889e-2f4449287ee6)

=> On remarque donc que le problème est résolu ! 





## Situation 2 : 



### Identification de l'erreur 

### Collecte des symptômes 

### Description du problème

### Proposition de solutions 
