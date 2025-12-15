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
* Web : pour l'allumé nous devons tout d'abord exécuter le script `repair-config.sh` qui se trouve dans `/etc/apache2`. Une fois fait, nous pouvons écrire `apache2ctl start` dans le terminal du serveur Web pour démarrer apache.

Une fois tous les services allumé on peut essayer de se rendre sur blog.woodytoys.lab et www.woodytoys.lab via le navigateur links (`links http://blog.woodytoys.lab` et `links http://www.woodytoys.lab`).
* blog.woodytoys.lab
<img width="410" height="217" alt="Screenshot 2025-12-14 181820" src="https://github.com/user-attachments/assets/eddb8a2f-6a92-4872-bfdb-43d4049124f4" />  

Le blog s'affiche bien.

* `www.woodytoys.lab`
<img width="572" height="188" alt="Screenshot 2025-12-14 181932" src="https://github.com/user-attachments/assets/f665a216-ecb4-48a9-9a20-85b4f3fe31f5" />  

Nous avons une erreur `404 : Not Found`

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
Une fois la capture lancée, je réessaye de me rendre sur le site de Woodytoys `links www.woodytoys.lab`.
<img width="1493" height="828" alt="image" src="https://github.com/user-attachments/assets/d5551c76-2c6f-4ba2-93c7-b721f89aabf9" />


## 3. Identification et description du problème

## 4. Proposition de solution
