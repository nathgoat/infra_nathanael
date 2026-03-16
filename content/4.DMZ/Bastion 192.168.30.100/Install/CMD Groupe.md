Création de groupe de travail ex :

![[Pasted image 20260126120630.png]]
```
groupCreate -- group Administrateur -- owner NATH -- algo ed25519 -- size 256
```

Message de validation de la création du groupe "Administrateur"
![[Pasted image 20260126120659.png]]

Voir la liste des groupes crée :
```
groupList
```
![[Pasted image 20260126120916.png]]

Ajouter un membre à un Groupe :
```
groupAddMember --account NATH --group Administrateur
```

Voici la version remise au propre, structurée pour une doc de déploiement SSH Bastion :

## COMMANDES GROUPE — Bastion SSH

### Informations sur les groupes

|Commande|Description|
|---|---|
|`groupInfo`|Affiche les informations d'un groupe|
|`groupList`|Liste tous les groupes|
|`groupListServers`|Liste les serveurs associés à un groupe|
|`groupCreate`|Crée un nouveau groupe|
|`groupDelete`|Supprime un groupe|

### Commandes réservées au propriétaire du groupe

**Gestion des rôles**

|Commande|Description|
|---|---|
|`groupAddGatekeeper` / `groupDelGatekeeper`|Ajoute / Retire un gatekeeper|
|`groupAddAclkeeper` / `groupDelAclkeeper`|Ajoute / Retire un aclkeeper|
|`groupAddOwner` / `groupDelOwner`|Ajoute / Retire un propriétaire|
|`groupTransmitOwnership`|Transfère la propriété du groupe|

**Gestion des clés**

|Commande|Description|
|---|---|
|`groupGenerateEgressKey`|Génère une clé de sortie (egress)|
|`groupDelEgressKey`|Supprime une clé de sortie|

**Paramètres du groupe**

|Commande|Description|
|---|---|
|`groupModify`|Modifie les paramètres du groupe|
|`groupDestroy`|Détruit définitivement le groupe|

### Gestion des mots de passe

|Commande|Description|
|---|---|
|`groupListPasswords`|Liste les mots de passe du groupe|
|`groupGeneratePassword`|Génère un nouveau mot de passe|

### Gestion des membres

|Commande|Description|
|---|---|
|`groupAddMember`|Ajoute un membre au groupe|
|`groupDelMember`|Retire un membre du groupe|

### Gestion des accès invités

|Commande|Description|
|---|---|
|`groupListGuestAccesses`|Liste les accès invités|
|`groupAddGuestAccess`|Ajoute un accès invité|
|`groupDelGuestAccess`|Supprime un accès invité|

### Gestion des serveurs du groupe

|Commande|Description|
|---|---|
|`groupDelServer`|Retire un serveur du groupe|