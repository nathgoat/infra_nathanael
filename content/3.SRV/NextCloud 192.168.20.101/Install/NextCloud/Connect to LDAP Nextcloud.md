## 🧩 1. Introduction – Connexion de Nextcloud à LDAP / Active Directory

Cette procédure explique comment **connecter Nextcloud à un annuaire LDAP / Active Directory (AD)** afin de centraliser l’authentification des utilisateurs.  
Grâce à cette intégration, les comptes et groupes existants de l’entreprise peuvent se connecter à Nextcloud en utilisant leurs **identifiants du domaine Windows**, sans création manuelle de comptes.  
L’objectif est de permettre à Nextcloud d’importer automatiquement les **utilisateurs, groupes et unités d’organisation (OU)** depuis le serveur AD, pour une gestion simplifiée et cohérente des accès.

Avant toute chose nous allons activer LDAP sur NextCloud mais pour se faire il est nécessaire d'y ajouter la librairie directement en ligne de commande :

	apt-get install php-ldap
	systemctl restart apache2

Puis revenir sur l'interface (F5) et aller chercher l'application 
![[Pasted image 20251027115922.png]]

Activer le module :
![[Pasted image 20251027115950.png]]

Ce rendre dans :
![[Pasted image 20251027120222.png]]
Puis trouver dans "Administration" le module de setting LDAP :
![[Pasted image 20251027120313.png]]

Et commencer la configuration :
![[Pasted image 20251028091958.png]]
```
	Hôte= IP serveur 
	Port= [Détecter le port]
	Utilisateur DN= Rentrer l'user crée dans l'AD (j'ai crée un user Nextcloud                         dans mon AD) + son emplacement + le DC (ici texier.nt))
	MDP= mdp de l'user Nextcloud crée
	DN= emplacement 
```


![[Pasted image 20251028092605.png]]

Tester la configuration DN ect.
![[Pasted image 20251028092323.png]]
Puis vérifier que la conf soit OK (vert)
![[Pasted image 20251028092333.png]]
Faire continuer :

#### Utilisateurs 
![[Pasted image 20251028092718.png]]
Pour modifier classes objets faire :
![[Pasted image 20251028092753.png]]

Ensuite vérifier la configuration si OK et continuer 
![[Pasted image 20251028092850.png]]
Il affiche bien mes 3 users AD 

#### Attribut et connexion 
![[Pasted image 20251028093144.png]]

![[Pasted image 20251028093045.png]]

#### Groupes 
Sélectionner les groupes puis tester la vérification
![[Pasted image 20251028101046.png]]
![[Pasted image 20251028101149.png]]
![[Pasted image 20251028101101.png]]