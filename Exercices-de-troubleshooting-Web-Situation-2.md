# Exercices de troubleshooting Web Situation 2
* Auteur(s) : STEVANT William
* Date : 13/12/25
* Usage des IAGs : Reverso pour la correction de l'orthographe.

## 1. Bug Report
### Contexte : 
L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée à nouveau par le même stagiaire que précédemment.  Le serveur gère toujours deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.  

Aujourd'hui, le site http://www.woodytoys.lab refuse de s'afficher.  Par contre, la page d'accueil est bel et bien accessible via http://www.woodytoys.lab/index.html.  Le blog, quant à lui, ne semble pas touché par la même bizarrerie.

### Schéma de l'infrastructure de Woodytoys : 
<img width="872" height="678" alt="Screenshot 2025-12-14 164418" src="https://github.com/user-attachments/assets/b8d87b2f-35ee-404b-b82d-bc9d6b2a693b" />

### Comment réalisé le bug : 
Tout d'abord, il faut commencer par allumer tous les appareils de la simulation GNS3 en appuyant sur la flèche verte.  
Une fois tous les appareils allumés, on peut démarrer tous les services nécessaires :
* **DHCP** : pour l'allumer, nous devons écrire `dhcpd -d` dans le terminal du serveur DHCP
* **DNS** : pour l'allumer, nous devons écrire `named -g` dans le serveur résolveur et SOA. le `-g` nous sert à voir les logs
* **Web** : pour l'allumer, nous devons tout d'abord exécuter le script `repair-config.sh` qui se trouve dans `/etc/apache2`. Une fois fait, nous pouvons écrire `apache2ctl start` dans le terminal du serveur Web pour démarrer Apache.

Une fois tous les services allumé on peut essayer de se rendre sur blog.woodytoys.lab et www.woodytoys.lab via le navigateur links (`links http://blog.woodytoys.lab` et `links http://www.woodytoys.lab`).
* `http://blog.woodytoys.lab`
<img width="410" height="217" alt="Screenshot 2025-12-14 181820" src="https://github.com/user-attachments/assets/eddb8a2f-6a92-4872-bfdb-43d4049124f4" />  

Le blog s'affiche bien.

* `http://www.woodytoys.lab`
<img width="572" height="188" alt="Screenshot 2025-12-14 181932" src="https://github.com/user-attachments/assets/f665a216-ecb4-48a9-9a20-85b4f3fe31f5" />  

Nous avons une erreur `404 : Not Found`

## 2. Collecte des symptômes
### Liste des outils :
* WireShark
* nano
* links
* netstat -nltpu
* ps -A

### Analyse du trafic : 
Je commence par lancer une capture WireShark pour pouvoir analyser le trafic des différentes actions que je vais réaliser par la suite et voir les potentielles erreurs.  
Une fois la capture lancée, je réessaie de me rendre sur le site de Woodytoys `links http://www.woodytoys.lab`.
<img width="1493" height="828" alt="image" src="https://github.com/user-attachments/assets/d5551c76-2c6f-4ba2-93c7-b721f89aabf9" />

Nous pouvons voir à la tram 6, comme quand nous avons essayé de d'aller sur le site, une erreur 404 apparaît donc Apache n'arrive pas à trouver le fichier HTML du site.

Il est possible qu'Apache n'écoute pas les bons ports. Nous allons donc vérifier cela en faisant `netstat -nltpu` pour afficher les ports qui sont en écoute.
```conf
root@www:/# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp6       0      0 :::80                   :::*                    LISTEN      979/apache2    
```
Ici, nous voyons qu'un seul port est en mode écoute. Il s'agit du port 80 qui est le port par défaut pour le protocole HTTP.  
Nous irons vérifier plus tard si c'est le bon port qui est en mode écoute.

Cette fois-ci, nous allons retourner sur le site mais en précisant le chemin d'accès via la commande `links http://www.woodytoys.lab/index.html`. Cette fois-ci, le site s'affiche bien.  
L'erreur vient donc du chemin d'accès renseigné par le Virtual Hosting.

## 3. Identification et description du problème
Sur la base des différentes pistes trouvées, nous pouvons penser que le problème se trouve au niveau du Virtual Host de `www.woodytoys.lab`. Pour accéder au fichier de configuration, nous pouvons taper `nano /etc/apache2/sites-available/www-woodytoys-lab.conf`.
```conf
<VirtualHost *:80>
        ServerName www.woodytoys.lab

        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html/www
        DirectoryIndex home.html

        ErrorLog ${APACHE_LOG_DIR}/www/error.log
        CustomLog ${APACHE_LOG_DIR}/www/access.log combined
</VirtualHost>
```
Nous pouvons constater que c'est bien le port 80 qui est utilisé, donc il n'y a pas d'erreur à ce niveau-là.  Ensuite nous pouvons enquêter sur la piste du mauvais chemin d'accès. Pour cela, nous pouvons nous rendre dans le dossier : `DocumentRoot` (`cd /var/www/html/www`).  
Une fois dans le dossier, nous pouvons faire un `ls` pour voir les différents fichiers se trouvant dans le dossier.
```sh
root@www:/var/www/html/www# ls
index.html

```
Un seul fichier se trouve dans le dossier et il n'y a même pas le fichier `home.html` cité dans la configuration du Virtual Host.   

## 4. Proposition de solution
Pour régler le problème du site inaccessible, il suffit juste de changer la ligne du `DirectoryIndex` en `index.html` car c'est le seul fichier présent dans le `DocumentRoot`.
```conf
<VirtualHost *:80>
        ServerName www.woodytoys.lab

        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html/www
        DirectoryIndex index.html

        ErrorLog ${APACHE_LOG_DIR}/www/error.log
        CustomLog ${APACHE_LOG_DIR}/www/access.log combined
</VirtualHost>
```

Un autre moyen de trouver la solution est juste de se dire que quand on précise le `/index.html`, le site s'ouvre correctement et que donc il suffisait simplement de remplacer le `home.html` par `index.html`.

Une fois le problème résolu, nous pouvons redémarrer Apache via la commande `apache2ctl restart` et de réessayer de faire `links http://www.woodytoys.lab`.
<img width="836" height="611" alt="image" src="https://github.com/user-attachments/assets/ebc07e66-879a-41fa-a2c7-100d69876944" />

C'est bon, nous avons de nouveau accès à la page de `www.woodytoys.lab`, le problème est donc résolu.