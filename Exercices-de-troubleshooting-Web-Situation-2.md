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
Tout d'abord, il faut commencer par allumé tous les appareils de la simulation GNS3 en appuient sur la fleche verte.  
Une fois tout les appareils allumé on peux démarrer tout les services nécessaires :
* DHCP : pour l'allumé nous devons écrire `dhcpd -d` dans le terminal du serveur DHCP
* DNS : pour l'allumé nous devons écrire `named -g` dans le serveur résolveur et SOA. le `-g` nous sert a voir les logs
* Web : pour l'allumé nous devons créer le dossier `mods-enabled` dans `/etc/apache2/mods-enabled` grace a `mkdir /etc/apache2/mods-enabled` si il n'exite pas encore. Ensuite si ils ne sont pas encore la, on peux charger les 2 modules nécessaires a Apache grâce à la commande `a2enmod mpm_prefork` et `a2enmod authz_core`. Une fois les pré-requis fait, on peut écrire `apache2ctl start` dans le terminal du serveur Web pour démarrer apache.

Une fois tous les services allumé on peut essayer de se rendre sur blog.woodytoys.lab et www.woodytoys.lab via le navigateur links (`links blog.woodytoys.lab` et `links www.woodytoys.lab`).

## 2. Collecte des symptômes
### Liste des outils :
* WireShark
* Logs des différents services
* nano
* links
* netstat -nltpu
* ps -A

### Analyse du trafic : 
Je commence par lancer une capture WireShark pour pouvoir analyser le trafic des différentes actions que je vais réaliser par la suite et voire les potentiels erreurs.  
Une fois la capture lancée, je réessaye de me rendre sur le site de Woodytoys `links blog.woodytoys.lab` et `links www.woodytoys.lab`





je tente de faire `ping blog.woodytoys.lab` et `ping http://www.woodytoys.lab`

## 3. Identification et description du problème

## 4. Proposition de solution
