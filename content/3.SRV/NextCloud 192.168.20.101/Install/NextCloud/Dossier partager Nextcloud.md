## 📁 2. Introduction – Partage de fichiers par groupe dans Nextcloud

Cette procédure décrit la mise en place de **partages de fichiers basés sur les groupes LDAP / AD** dans Nextcloud.  
Elle permet d’attribuer des **dossiers dédiés** à chaque service ou équipe (par exemple : RH, Comptabilité, IT), tout en définissant des **droits d’accès personnalisés** (lecture, écriture, suppression).  
L’objectif est d’assurer une **organisation claire et sécurisée des espaces de travail**, où chaque utilisateur accède uniquement aux fichiers de son groupe, conformément à la structure de l’entreprise.

Créer des dossiers spécifiques à chaque groupe 

Pour commencer il nous faudra prendre Group Folder Extension et l'activer 
![[Pasted image 20251028101501.png]]

Ensuite dans : 
Paramètres d'administration => Groupe d'équipe 
![[Pasted image 20251028101703.png]]

Crée un dossier (exemple: Compta) puis lui donner les droits 
![[Pasted image 20251028101813.png]]

L'utilisateur lié à Compta dans LDAP est Joseph
![[Pasted image 20251028102413.png]]
Le dossier d'équipe crée apparait bien dans ces fichiers

Alors que si on prend l'utilisateur Noé qui fait partie de Ingénieur, il n'a pas accès à Compta (car il n'est pas du groupe Comptabilité dans LDAP)
![[Pasted image 20251028102704.png]]
Le processus marche belle et bien. 

Crée autant de groupe / utilisateurs et les associer pour gérer au mieux le partage de fichier