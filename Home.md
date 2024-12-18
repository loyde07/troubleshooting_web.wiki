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

- Changer le numéro de port (on le change au niveau du virtualHost tout en haut) dans le fichier /etc/apache2/sites-enabled/blog-woodytoys-lab.conf : 
![Capture d'écran 2024-12-18 210041](https://github.com/user-attachments/assets/3dad2b3e-6abc-480b-a940-7f9ccd29b87f)
ou 
- Laisser le port ainsi et depuis le client on affiche le site de cette façon
links http://blog.woodytoys.lab:8000, en rajoutant le numéro de port à la fin 

Peu importe le choix, le résultat sera le même : 

![Capture d'écran 2024-12-18 210220](https://github.com/user-attachments/assets/3d936d08-c2ee-4e52-889e-2f4449287ee6)

=> On remarque donc que le problème est résolu ! 





## Situation 2 : 

### Identification de l'erreur 

La requête faite par le client via la commande "links" pour afficher le site www.woodytoys.lab est rejetée: 
- links http://www.woodytoys.lab : 
![Capture d'écran 2024-12-18 222137](https://github.com/user-attachments/assets/fbca8069-697f-437c-992f-9cb0b2526770)


En revanche, la rêquete pour le site blog.woodytoys.lab fonctionne : 
- links http://blog.woodytoys.lab : 
![Capture d'écran 2024-12-18 224336](https://github.com/user-attachments/assets/ef430390-2f55-4753-b78e-6611deddfbf0)



### Collecte des symptômes 

Lorsque l'on analyse le serveur web en tapant les commandes netstat -nltp apache2ctl -S, celles -ci montrent que l'utilisation du port et la configuration n'ont rien d'inhabituel.
![Capture d'écran 2024-12-18 222919](https://github.com/user-attachments/assets/0c0770b7-aeea-4dba-be31-c3a91a7f781d)
![Capture d'écran 2024-12-18 231115](https://github.com/user-attachments/assets/38b03806-a621-4670-95ee-b80e18ce865e)

A l'aide d'une capture WireShark de la page [www.woodytoys.lab], on voit que la demande a bien été reçu par le serveur. En revanche le serveur renvoi "404 Not Found"
![Capture d'écran 2024-12-18 222544](https://github.com/user-attachments/assets/d1e8195d-a14e-426d-af6a-8eddb13a20c6)
![Capture d'écran 2024-12-18 222638](https://github.com/user-attachments/assets/2338bf64-5b96-4ffa-822f-145336d7dcd3)
=> L'erreur "404 Not Found" sous-entend que le serveur web est accessible et a bien reçu la requête, mais qu’il n’a pas trouvé la ressource demandée à l’adresse indiquée.

### Description du problème

Dû à l'erreur "404 Not Found" on comprend que surement dans la configuration de base de la page www, le serveur ne cherche pas au bon endroit ou alors qu'il ne trouve pas ce qu'il cherche
On va analyser en entrant dans le fichier de configuration du www-woodytoys-lab.conf via à la commande "nano" (nano www-woodytoys-lab.conf) 

![Capture d'écran 2024-12-18 223329](https://github.com/user-attachments/assets/bd1d0e3e-d34e-4e5c-b440-c809da51dac8)

=> On remarque donc une ligne de commande dans lequel DirectoryIndex à été configuré sur home.html

( Lorsque l'on va dans le répertoire /var/www/html/www via la commande "ls", on remarque ce fichier n'existe pas, il n'y a que index.html On comprend donc que "home.html" est un fichier dit "par défaut" quand il n'y a pas de fichier indiqué )
![Capture d'écran 2024-12-18 232530](https://github.com/user-attachments/assets/2d1d77b6-5d69-4987-a491-9a7ec2f0a18d)

Donc on voit par cette ligne du fichier de configuration que le fichier www-woodytoys-lab.conf est configuré pour utiliser un répertoire HTML inexistant. Le serveur ne peut donc pas localiser la page demandée et génère une erreur 404.

### Proposition de solutions 
 
La solution : 

- Supprimer cette ligne" DirectoryIndex home.html", ou 
- Remplacer home.html par index.html

links http://www.woodytoys.lab : 

![Capture d'écran 2024-12-18 223952](https://github.com/user-attachments/assets/fae48d88-db8f-4987-a8c8-62720ec02596)

links http://blog.woodytoys.lab : 
![Capture d'écran 2024-12-18 224336](https://github.com/user-attachments/assets/601407d0-ffbd-4853-be10-ccd4a7f63c9e)


### PS :  Configuration en début de troubleshooting : 

mkdir /etc/apache2/mods-enabled

mkdir /etc/apache2/sites-enabled

a2enmod mpm_prefork

a2enmod authz_core

a2enmod dir

a2enmod mime


