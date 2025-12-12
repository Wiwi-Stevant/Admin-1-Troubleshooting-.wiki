# Exercices-de-troubleshooting-DHCP N°2
* Auteur(s) : STEVANT William (he202476)
* Date : 10/11/25
## 1. Bug Report
Dans le fichier GNS3 simulant le réseau DHCP et DNS tournant sur le système Linux.
Une seule personne à la fois est capable de se connecter à internet et la connexion est très instable.

## 2. Collecte des symptômes
Grâce à la commande **ip a** je vois que l'IP des clients apparaît et disparaît. Je vois aussi grâce à l'outil WireShark que tous les pings fait avec sur les appareils clients ont la même IP source.

### Liste des outils :
* Wireshark
* ps -A
* ping
* ip a
* nano

## 3. Identification et description du problème
En voyant les IP similaires chez les clients, j'en ai conclu que l'erreur venait du serveur DHCP.
Pour vérifier la configuration du DHCP, j'ai utilisé la commande **nano /etc/dhcp/dhcpd.conf**. 
La ligne **range**, qui est censée donner une fourchette de toutes les IP adressables, ne laissait qu'une seule IP possible :
> range 192.168.0.10 192.168.0.10;

## 4. Proposition de solution
Pour régler le bug j'ai donc corrigé l'ancienne ligne range en cela pour donner des IPs de **192.168.0.3** à **192.168.0.253** :
> range 192.168.0.3 192.168.0.253;

Et j'ai fini par relancer le serveur, et pour m'assurer que tout fonctionnait bien j'en ai profité pour re-vérifier les IP des clients pour m'assurer qu'elles étaient bien différentes et faire des pings vers internet (_ping www.google.com_).
<img width="828" height="587" alt="direction" src="https://github.com/user-attachments/assets/c3bd5f94-9b4b-4d76-8b1f-8abadd2c1b9d" />
<img width="939" height="585" alt="atelier" src="https://github.com/user-attachments/assets/b20312cf-35b0-4183-a5d7-409d98a6a939" />