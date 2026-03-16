Ajouter un serveur distant au Bastion (The Bastion OVH) 

> **Contexte** : Procédure pour enregistrer un nouveau serveur SSH dans un groupe du Bastion.  
> **Infra de référence** : Bastion `192.168.30.100` → Serveur Apache2 `192.168.30.2` (port `45222`)

##  Prérequis

- Être connecté au Bastion en tant qu'**Owner** ou **ACLkeeper** du groupe cible
- Avoir accès root direct au serveur distant (console VMware ou SSH direct)
- Connaître : IP du serveur, port SSH, user cible (`root`)

---

## ÉTAPE 1 — Récupérer la clé publique du groupe (sur le Bastion)

```bash
groupInfo --group <NOM_GROUPE>
```

Copier **toute la ligne** `keyline` affichée, qui ressemble à :
![[Pasted image 20260309101401.png]]

```
from="192.168.30.100" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIG15MQXlc9nFEinAmKdZYmiyszTQus8GYpEdxNWnsAtm Admin@fix-my-config-please-missing-bastion-name:1772999385
```

---

## ÉTAPE 2 — Préparer le serveur distant

Se connecter en root sur le serveur cible (console VMware ou SSH direct).

### 2.1 — Créer le dossier SSH et déposer la clé

```bash
mkdir -p /root/.ssh
echo 'from="192.168.30.100" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIG15MQXlc9nFEinAmKdZYmiyszTQus8GYpEdxNWnsAtm Admin@fix-my-config-please-missing-bastion-name:1772999385' > /root/.ssh/authorized_keys
chmod 700 /root/.ssh
chmod 600 /root/.ssh/authorized_keys
```

### 2.2 — Vérifier la configuration SSH (`/etc/ssh/sshd_config`)

```bash
nano /etc/ssh/sshd_config
```

S'assurer que ces lignes sont **actives (non commentées)** :

```
PermitRootLogin yes
PubkeyAuthentication yes
```

### 2.3 — Vérifier PAM (`/etc/pam.d/sshd`)

```bash
nano /etc/pam.d/sshd
```

Commenter la ligne suivante si présente :

```
#@include common-auth
```

> Cette ligne force une authentification PAM supplémentaire qui interfère avec la clé SSH.

### 2.4 — Redémarrer SSH

```bash
systemctl restart sshd
```

### 2.5 — Vérification finale

```bash
# Vérifier la clé
cat /root/.ssh/authorized_keys

# Vérifier les droits
ls -la /root/.ssh/

# Vérifier que sshd écoute sur le bon port
systemctl status sshd
```

Résultat attendu des droits :

```
drwx------ /root/.ssh/          (700)
-rw------- authorized_keys      (600)
```

---

## ÉTAPE 3 — Ajouter le serveur au groupe (sur le Bastion)

```bash
groupAddServer --group <NOM_GROUPE> --host <IP_SERVEUR> --port <PORT> --user root
```
## ÉTAPE 4 — Vérification

```bash
# Lister les serveurs du groupe
groupListServers --group Admin
```

---

Désactiver **PasswordAuth** : (passer de yes à no pour retirer le SSH direct)
Objectif : avoir l'accès seulement via le BASTION
![[Pasted image 20260309100649.png]]

Accès = OK
![[Pasted image 20260309101023.png]]