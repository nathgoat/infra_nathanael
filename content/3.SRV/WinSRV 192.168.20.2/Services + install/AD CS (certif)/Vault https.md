# ROCÉDURE HTTPS Vaultwarden + AD CS (Apache reverse proxy)

## 0) Pré-requis

- DNS OK : `ntvault.texier.nt -> 192.168.20.100` (mets ton IP)
- Vaultwarden fonctionne en HTTP : `http://192.168.20.100:8080`
- Tu as accès à ta CA AD CS : `http://winsrv01/certsrv`


## 1) Sur Debian \ VM Vaultwarden

### 1.1 Créer le dossier certificats

`sudo mkdir -p /etc/ssl/bts2 cd /etc/ssl/bts2`
### 1.2 Générer la clé privée

`sudo openssl genrsa -out ntvault.texier.nt.key 2048 sudo chmod 600 ntvault.texier.nt.key`

### 1.3 Créer le fichier SAN

`sudo nano san-ntvault.cnf`

```
[ req ]
default_bits       = 2048
prompt             = no
default_md         = sha256
distinguished_name = dn
req_extensions     = req_ext

[ dn ]
C  = FR
ST = BTS
L  = Local
O  = TEXIER
CN = ntvault.texier.nt

[ req_ext ]
subjectAltName = @alt_names

[ alt_names ]
DNS.1 = ntvault.texier.nt
DNS.2 = ntvault
IP.1 = 192.168.20.100

```

### 1.4 Générer la CSR

👉 Copier **tout** le bloc `BEGIN/END`.

```
sudo openssl req -new -key ntvault.texier.nt.key -out ntvault.texier.nt.csr -config san-ntvault.cnf
cat ntvault.texier.nt.csr
```

## 2) Sur Windows (AD CS) — Signature

Sur `http://winsrv01/certsrv` :
![[Pasted image 20260212195615.png]]

1. **Demander un certificat**
2. **Demande avancée**
3. **Soumettre une demande**
4. Coller la CSR
5. Modèle : **Web Server**
6. Télécharger en **Base-64** → tu obtiens un `.cer` (ex: `certnew.cer` ou `ntvault.cer`)

Récupérer aussi la CA (Base-64) :

- Export via `certmgr.msc` (cert CA) → `BTS-CA.cer`  
    _(ou “Télécharger la chaîne de certificats” sur certsrv)_


## 3) Copier sur Debian + fullchain

### 3.1 Copier avec WinSCP dans :

`/etc/ssl/bts2/`
![[Pasted image 20260212195409.png]]

Fichiers à copier :

- `ntvault.cer` (ou `certnew.cer`) ← cert serveur
- `BTS-CA.cer` ← cert CA

### 3.2 Renommer + fullchain

```
cd /etc/ssl/bts2

# si ton cert s'appelle ntvault.cer :
sudo mv ntvault.cer ntvault.texier.nt.crt

# si ton cert s'appelle certnew.cer :
# sudo mv certnew.cer ntvault.texier.nt.crt

sudo mv BTS-CA.cer BTS-CA.crt

sudo cat ntvault.texier.nt.crt BTS-CA.crt > fullchain.crt

```

### 3.3 Vérifier le fullchain

`grep "BEGIN CERTIFICATE" -n fullchain.crt`

✅ attendu : **2 BEGIN CERTIFICATE** minimum.


## 4) Installer Apache + modules (sur la VM Vaultwarden)

### 4.1 Installation

`sudo apt update sudo apt install -y apache2`

### 4.2 Modules requis

`sudo a2enmod ssl sudo a2enmod proxy sudo a2enmod proxy_http sudo a2enmod proxy_wstunnel sudo a2enmod rewrite`

---

## 5) Apache — vhost HTTPS reverse proxy vers Vaultwarden :8080

Créer le fichier :

`sudo nano /etc/apache2/sites-available/ntvault-ssl.conf`

```
<VirtualHost *:443>
    ServerName ntvault.texier.nt

    SSLEngine on
    SSLCertificateFile /etc/ssl/bts2/fullchain.crt
    SSLCertificateKeyFile /etc/ssl/bts2/ntvault.texier.nt.key

    ProxyPreserveHost On

    # HTTP vers Vaultwarden
    ProxyPass        / http://127.0.0.1:8080/
    ProxyPassReverse / http://127.0.0.1:8080/

    # WebSocket (notifications Bitwarden)
    RewriteEngine On
    RewriteCond %{HTTP:Upgrade} =websocket [NC]
    RewriteRule /(.*) ws://127.0.0.1:8080/$1 [P,L]
</VirtualHost>

```

Activer le site + test + reload :

`sudo a2ensite ntvault-ssl.conf sudo apache2ctl configtest sudo systemctl reload apache2`

## 6) Tests

### 6.1 Apache écoute bien en 443

`sudo ss -tulpn | grep :443`

### 6.2 Certificat servi (chaîne OK)

`openssl s_client -connect ntvault.texier.nt:443 -servername ntvault.texier.nt -showcerts </dev/null 2>/dev/null | grep "BEGIN CERTIFICATE" -n`

✅ attendu : **2 BEGIN CERTIFICATE** minimum.

### 6.3 Test navigateur

`https://ntvault.texier.nt`

![[Pasted image 20260212195325.png]]