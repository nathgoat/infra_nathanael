##### Crée le réseau virtuel SYNC
Dans un premier temps crée un réseau virtuel sur VMware en 10.0.0.0 qui fera office de liaison entre les deux pfSense 

	10.0.0.0 CIDR /29 

##### Puis l'ajouter au interface pfSense
pfSense01 - SYNC `10.0.0.2/24` Master
pfSense02 - SYNC `10.0.0.3/24` Backup


### Activer la synchro d’état (pfsync)

**But :** partager les connexions actives entre les 2 pfSense.  
(Si le Master tombe, le Backup garde les sessions ouvertes)

Sur le MASTER Seulement 
➡️ **System → High Availability 

![[Pasted image 20251029153901.png]]
![[Pasted image 20251029153930.png]]
Possible d'activer le Sync ADMIN
Activer toutes les fonctionnalités avec Toggle All (à votre choix)
![[Pasted image 20251029153949.png]]

Pour le BACKUP, seulement faire la configuration **pfsync** pas **XMLRPC sync**
C'est le MASTER qui push pas le BACKUP

##### Configuration IPs (CARP) sur MASTER

C’est lui qui crée les IP virtuelles CARP, puis ces IP sont automatiquement synchronisées vers le Backup grâce à la configuration XMLRPC de l'étape d'avant.

➡️ **Interfaces → Virtual IPs → Add → Type = CARP**
![[Pasted image 20251029155133.png]]




![[Pasted image 20251031105042.png]]