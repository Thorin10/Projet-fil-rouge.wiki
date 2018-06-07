# **Groupe Projetfilrouge & NodeJS**

## **Code API réalisé en Nodejs**

Pour se connecter à notre API.
Il faut faire plusieurs choses comme on a pas de middleware on le fait en LDAP(**_Lightweight Directory Access Protocol_**.)

En premier temps on a codé notre application sur **Visual Studio**.

Téléchargé Visual Studio :

https://www.visualstudio.com/fr/downloads/?rr=https%3A%2F%2Fwww.google.fr%2F

Ensuite quand vous avez installé Visual Studio.
On télécharge _**npm i**_ va installer tous les modules du node.js

Par la suite avec notre machine virtuel de Windows-Server (**ServerP**) on a installé le AD CS (**Active Directory Certificate Services**)
On l'installer dans Gestion des Serveurs puis Ajout des rôles et on sélectionne le AC-DS.

On crée une carte réseau pour qu'il puisse se connecter à L'API depuis notre ServerP
On entre la commande :

./index.js --url ldaps://10.0.0.1:636 --user Administrateur@DOMAIN.COM --pass Passw0rd33
Bien entendu en laissant la machine virtuel tournée.

Pour l'afficher vous allez sur **Google.com** et vous entrez l'url suivant :

http://localhost:3000/api

Et vous êtes connectés sur notre API (Pour le Projet filRouge & NodeJs)