## COMMANDES USER — Bastion SSH

### Informations sur les comptes

|Commande|Description|
|---|---|
|`accountList`|Liste tous les comptes utilisateurs|
|`accountInfo`|Affiche les informations d'un compte|
|`accountCreate`|Crée un nouveau compte|
|`accountDelete`|Supprime un compte|
|`accountUnexpire`|Réactive un compte expiré|
|`accountUnlock`|Déverrouille un compte bloqué|
|`accountFreeze`|Gèle un compte (désactivation temporaire)|
|`accountUnfreeze`|Dégèle un compte|
|`accountModify`|Modifie les paramètres d'un compte|
|`accountPIV`|Gère l'authentification PIV du compte|

### Credentials entrants — Ingress (utilisateur → Bastion)

|Commande|Description|
|---|---|
|`accountListIngressKeys`|Liste les clés SSH entrantes du compte|
|`accountMFAResetPassword`|Réinitialise le mot de passe MFA|
|`accountMFAResetTOTP`|Réinitialise le TOTP (authentification à deux facteurs)|

### Credentials sortants — Egress (Bastion → serveur)

|Commande|Description|
|---|---|
|`accountListEgressKeys`|Liste les clés SSH sortantes du compte|
|`accountGeneratePassword`|Génère un mot de passe de sortie|
|`accountListPasswords`|Liste les mots de passe enregistrés|

### Gestion des commandes restreintes

|Commande|Description|
|---|---|
|`accountGrantCommand`|Autorise l'accès à une commande restreinte|
|`accountRevokeCommand`|Révoque l'accès à une commande restreinte|

### Gestion des accès aux serveurs

|Commande|Description|
|---|---|
|`accountListAccesses`|Liste les accès serveurs d'un compte|
|`accountAddPersonalAccess`|Ajoute un accès personnel à un serveur|
|`accountDelPersonalAccess`|Retire un accès personnel à un serveur|
|`whoHasAccessTo`|Liste les utilisateurs ayant accès à un serveur donné|