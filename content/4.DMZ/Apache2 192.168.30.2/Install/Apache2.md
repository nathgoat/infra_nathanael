### 🌍 **Installation et Configuration du Serveur Web Apache2**

Ce document présente les étapes d’installation, de configuration et de vérification du bon fonctionnement du **serveur web Apache2**.  
Il décrit la mise en place du service, la gestion des sites virtuels, la configuration des ports d’écoute, ainsi que les tests de connexion pour assurer l’accessibilité du serveur via le réseau.

Dans l'installation de la machine Debian13, sélectionner : 
	**web server** 
Pour avoir directement le paquet Apache2 d'installer sur la machine
![[Pasted image 20251017161200.png]]
Apache2 est maintenant directement sur le serveur 

Pour modifier le code aller dans :

	/var/www/html/index.html

Il est possible de crée plusieurs dossier/fichier selon votre site comme :
	script.css / page01.html  ect...



Puis pour relancer le system : 
systemctl **reload/restart** apache2

Après relance, votre site devrait être prêt

	Command: http://192.168.30.2

![[Pasted image 20251017162637.png]]

Solution d'hébergement en ligne avec Cloudflare dans un autre TP