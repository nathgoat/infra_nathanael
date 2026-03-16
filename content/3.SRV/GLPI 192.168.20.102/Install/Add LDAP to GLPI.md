Avant tout vérifier si LDAP est déjà sur la machine :
`php -m | grep ldap`
![[Pasted image 20260222154612.png]]

Faire le test de connexion AD 
Si OK suite 

Ne pas oublier crée l'user glpi-bind dans l'annuaire 
```
ldapsearch -x -H ldap://192.168.20.2 \
-D "glpi-bind@texier.nt" \
-W -b "dc=texier,dc=nt"
```
Puis rentrer le mdp user de glpi-bind crée juste avant 

Dans GLPI accès Authentification 
![[Pasted image 20260222155949.png]]

La config : (liste en bas)
![[Pasted image 20260222160158.png]]
### 🔹 Nom
AD-TEXIER
### 🔹 Serveur
192.168.20.2
### 🔹 Port
389 + activé
### 🔹 BaseDN

dc=texier,dc=nt
### 🔹 Utiliser bind
➡ Oui
### 🔹 DN du compte

glpi-bind@texier.nt
### 🔹 Mot de passe du compte
Jo49!@gad
### 🔹 Filtre de connexion
(&(objectClass=user)(!(objectClass=computer)))
### 🔹 Champ de l’identifiant
`uid`
sAMAccountName
### 🔹 Champ de synchronisation
objectGUID

Quand le bouton de synchronisation LDAP apparait, faire ceci.
![[Pasted image 20260222164122.png]]

Ensuite = Recherche les users puis 'Action' et importé 

Les utilisateurs de l'AD sont maintenant synchroniser avec GLPI via LDAP
![[Pasted image 20260222164238.png]]