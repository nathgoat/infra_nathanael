### 🌐 **Installation et Configuration du Service DNS – Windows Server**

Ce document décrit les étapes de déploiement et de configuration du **service DNS (Domain Name System)** sur un serveur Windows.  
Il présente la mise en place du rôle DNS, la création de zones directes et inverses, ainsi que la configuration des enregistrements nécessaires pour assurer la **résolution des noms** au sein du réseau local et l’intégration avec **Active Directory**.

Activer le rôle dans la gestion des rôles et fonctionnalités :
![[Pasted image 20251009211032.png]]

Poursuivre jusqu'à l'installation (résultat) puis installer le rôle avant de la configurer
![[Pasted image 20251009211210.png]]

Dans le gestionnaire de DNS s'assurer du bon fonctionnement de celui-ci 
![[Pasted image 20251017160558.png]]
![[Pasted image 20251017160734.png]]
L'Hôte A 192.168.20.2 est bien remonté et est activé