TP: Nathanael TEXIER BTS SIO
Avoir `https://website.texier.nt` en **cadenas sécurisé** (pas rouge) sur les PC.

![[Pasted image 20260118192358.png]]
# 1 Sur le SrvWeb, créer la clé + CSR avec SAN
## 1.1 Créer le dossier

`sudo mkdir -p /etc/ssl/bts2 cd /etc/ssl/bts2`

## 1.2 Générer la clé privée 
(NE JAMAIS la copier sur Windows/clients)

`sudo openssl genrsa -out website.texier.nt.key 2048 
`sudo chmod 600 website.texier.nt.key`

## 1.3 Créer le fichier SAN 

`sudo nano san.cnf`

Colle :
```
[ req ]
default_bits       = 2048
prompt             = no
default_md         = sha256
distinguished_name = dn
req_extensions     = req_ext

[ dn ]
C  = FR
ST = Some-State
L  = Paris
O  = Internet Widgits Pty Ltd
CN = website.texier.nt

[ req_ext ]
subjectAltName = @alt_names

[ alt_names ]
DNS.1 = website.texier.nt
```

![[Pasted image 20260118191834.png]]
## 1.4 Générer la CSR

`sudo openssl req -new -key website.texier.nt.key -out website.texier.nt.csr -config san.cnf`

Afficher / copier la CSR :
`cat /etc/ssl/bts2/website.texier.nt.csr`

---

# 2 Côté Windows Server (CA) — faire signer la CSR

![[Pasted image 20260118191733.png]]
## 2.1 Aller sur l’interface CA

Dans un navigateur :  
`http://NOM_DU_SERVEUR_CA/certsrv`
perso: https://winsrv01/certsrv

Puis :
- Demander un certificat
- Demande avancée
- Soumettre une demande 
- Coller la CSR (clé)
- **Modèle** : `Web Server`
- Télécharger en Base-64

J'obtiens:
- un cert serveur (ex: `.cer`)
- et/ou un `.p7b` (chaîne)

# 3 Export Windows → fichiers pour Apache 
Use WinSCP 

Si tu as un **.p7b**, ouvre le (double clic) → dedans tu verras :
- `website.texier.nt`
- `BTS-CA`

Pour chacun :  
double clic → onglet **Détails** → **Copier dans un fichier…**  
format : **Base-64 encoded X.509 (.CER)**

ce souvenir de l'emplacement de la copie

Je dois obtenir ces 2 fichiers :
- `website.texier.nt.crt`
- `BTS-CA.crt`

---

# 4 Copier les fichiers vers Debian (WinSCP)

Copier sur Debian dans :  
`/etc/ssl/bts2/`

Je dois avoir :
- `/etc/ssl/bts2/website.texier.nt.key`
- `/etc/ssl/bts2/website.texier.nt.crt`
- `/etc/ssl/bts2/BTS-CA.crt`

![[Pasted image 20260118191343.png]]


---

# 5 Côté Debian — construire le fullchain + activer Apache

## 5.1 Construire le fullchain (propre, sans doublons)

`cd /etc/ssl/bts2 sudo cat website.texier.nt.crt BTS-CA.crt > fullchain.crt`

## 5.2 Modifier le vhost SSL Apache

Éditer :
`sudo nano /etc/apache2/sites-available/website.texier.nt-ssl.conf`

Ajouter ou remplacer uniquement ces lignes :
```
SSLCertificateFile /etc/ssl/bts2/fullchain.crt 
SSLCertificateKeyFile /etc/ssl/bts2/website.texier.nt.key`
```

## 5.3 Tester et recharger Apache
```
sudo apache2ctl configtest 
sudo systemctl reload apache2`
```

---

# 6 Vérifications serveur (Debian)

## 6.1 Vérifier SAN
`openssl x509 -in /etc/ssl/bts2/website.texier.nt.crt -noout -text | grep -A2 "Subject Alternative Name"`

doit contenir : `DNS:website.texier.nt`

## 6.2 Vérifier que 2 certs sont envoyés

`openssl s_client -connect website.texier.nt:443 -servername website.texier.nt -showcerts </dev/null 2>/dev/null | grep "BEGIN CERTIFICATE" -n`

attendu : 2 “BEGIN CERTIFICATE”

---

# 7 Côté PC client (sans GPO) rendre le site “sécurisé”

## 7.1 Installer la CA BTS-CA sur le PC
Copie sur le PC : `BTS-CA.crt` (ou `BTS-CERTWEB.cer`)

Puis en **CMD admin** :
`certutil -addstore -f root C:\Temp\BTS-CA.crt`

Vérifier :
`certutil -store root | findstr /i BTS`

## 7.2 Vider le cache SSL
Option Internet

Sur le PC :
- Options Internet
- Onglet Contenu
- Effacer l’état SSL
- Fermer Edge / Chrome et relancer

## 7.3 Test final

Ouvrir :  
https://website.texier.nt
cadenas sécurisé 🔒

![[Pasted image 20260118191237.png]]