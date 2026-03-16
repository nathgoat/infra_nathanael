### 🧩 **Mise en Place et Gestion des Stratégies de Groupe (GPO) – Windows Server**

Ce document présente le déploiement, la configuration et la gestion des **Stratégies de Groupe (GPO – Group Policy Objects)** au sein d’un environnement **Active Directory**.  
Il décrit la création et le lien des GPO à des unités d’organisation (OU), la définition des paramètres de **sécurité, réseau et configuration utilisateur**, ainsi que les méthodes de **déploiement centralisé des règles et logiciels** pour garantir une administration cohérente et sécurisée du parc informatique.

Partons du principe que le service GPO à déjà été installé sur le serveur. 

	Outils => Gestion des stratégies de groupe

![[Pasted image 20251011202947.png]]

D'abord crée avec clic droite "New objet GPO"
Puis "Modifier"
![[Pasted image 20251011203734.png]]

Avec un exemple de configuration GPO :
##### Objectif mettre en place une stratégie de sécurisation 

Stratégie de mot de passe activé : 
**Selon la réglementation ANSSI**

	-12caractère_minimum
	-24mot_de_passe_historique
	-180jours_durée_vie_maximum
	-1jours_durée_vie_minimum
	-exigence_mot_passe

![[Pasted image 20251011204325.png]]

Stratégie de veille activé :
**Selon la réglementation ANSSI**

	-600sec
	-redemande le mot de passe après veille

![[Pasted image 20251011204736.png]]

Activé GPO :
![[Pasted image 20251011205253.png]]