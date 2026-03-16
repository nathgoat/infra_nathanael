# PROC AD-CS + SAN (Nextcloud / Apache)

Pré-requis

- DNS OK : `ntcloud.texier.nt -> 192.168.20.101`
- Apache2 installé + Nextcloud OK

# Debian : créer KEY + CSR (SAN)

`sudo mkdir -p /etc/ssl/bts2 cd /etc/ssl/bts2`

### 1.1 Clé privée

`sudo openssl genrsa -out ntcloud.texier.nt.key 2048 
`sudo chmod 600 ntcloud.texier.nt.key 
`

### 1.2 Fichier SAN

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
ST = BTS
L  = Local
O  = TEXIER
CN = ntcloud.texier.nt

[ req_ext ]
subjectAltName = @alt_names

[ alt_names ]
DNS.1 = ntcloud.texier.nt
DNS.2 = ntcloud
IP.1 = 192.168.20.101

```
### CSR

```
sudo openssl req -new -key ntcloud.texier.nt.key -out ntcloud.texier.nt.csr -config san.cnf

cat ntcloud.texier.nt.csr

```

 **Copier la CSR** (tout le bloc BEGIN/END)

---

# Windows CA : signer CSR

Sur le PC / serveur CA :

👉 `http://winsrv01/certsrv`

- Demander un certificat
- Demande avancée
- Soumettre une demande
- Coller la CSR
- Modèle : **Web Server**
- Télécharger le cert en **Base-64**

Tu obtiens : `certnew.cer`

Récupère aussi la CA : `BTS-CA.cer` (export Base-64 depuis le certmgr)

---

# Copier sur Debian (WinSCP)

Copier dans `/etc/ssl/bts2/` :

- `certnew.cer`
- `BTS-CA.cer`

![[Pasted image 20260124214153.png]]

# Debian : renommer + fullchain

```
cd /etc/ssl/bts2

sudo mv certnew.cer ntcloud.texier.nt.crt
sudo mv BTS-CA.cer BTS-CA.crt

sudo cat ntcloud.texier.nt.crt BTS-CA.crt > fullchain.crt

```

---
# Apache : mettre les 2 lignes SSL

Ouvrir le vhost SSL :

`sudo nano /etc/apache2/sites-available/ntcloud-ssl.conf`

Mettre :

```
SSLCertificateFile /etc/ssl/bts2/fullchain.crt 
SSLCertificateKeyFile /etc/ssl/bts2/ntcloud.texier.nt.key
```

Test + reload :

`sudo apache2ctl configtest sudo systemctl reload apache2`

---

# Vérif serveur (cert envoyé)

```
openssl s_client -connect ntcloud.texier.nt:443 -servername ntcloud.texier.nt -showcerts </dev/null 2>/dev/null | grep "BEGIN CERTIFICATE" -n

```

attendu : **2 BEGIN CERTIFICATE** minimum

---

# PC Client : installer la CA (si marche pas, mais normalement avec le domaine c'est ok)

Copier `BTS-CA.crt` sur le PC (ex: `C:\Temp\BTS-CA.crt`)

CMD admin :

`certutil -addstore -f root C:\Temp\BTS-CA.crt`

Vider cache SSL :

- `inetcpl.cpl` → Contenu → **Effacer l’état SSL**  
    ou en bonus :
    

`ipconfig /flushdns`

Test final :  
`https://ntcloud.texier.nt` 

![[Pasted image 20260124214112.png]]