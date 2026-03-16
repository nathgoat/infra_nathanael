# Procédure déploiement Bastion (jusqu’à connexion PuTTY)

## 1) Préparer le serveur (Debian)

```
apt update && apt upgrade -y apt install -y git
```

---
## 2) Télécharger Bastion et se positionner sur la dernière version

```
git clone https://github.com/ovh/the-bastion /opt/bastion
git -C /opt/bastion checkout $(git -C /opt/bastion tag | tail -1)
cd /opt/bastion
git switch -c prod-$(git describe --tags)

```

---
## 3) Installer les dépendances et Bastion

```
/opt/bastion/bin/admin/packages-check.sh -i
/opt/bastion/bin/admin/install-ttyrec.sh -a
/opt/bastion/bin/admin/install-yubico-piv-checker.sh -a
/opt/bastion/bin/admin/install --new-install
```

---
## 4) Créer le premier utilisateur admin Bastion

```
/opt/bastion/bin/admin/setup-first-admin-account.sh ADMIN auto
```

Remplacer `ADMIN` par le nom souhaité, puis coller la clé SSH publique demandée.

---
# Connexion SSH avec PuTTY

## 1) Générer une clé SSH avec PuTTYGen

- Générer une clé (RSA/Ed25519 selon ton choix)
- Ajouter une passphrase (recommandé)
- Sauvegarder la clé privée en `.ppk`
- Copier la clé publique affichée (celle collée lors de la création du user)

## 2) Configurer PuTTY

- Host Name : `IP_BASTION`
- Port : `22`
- Connection > Data > Auto-login username : `ADMIN`
- Connection > SSH > Auth > Credentials : sélectionner le fichier `.ppk`

## 3) Se connecter

Cliquer sur `Open`