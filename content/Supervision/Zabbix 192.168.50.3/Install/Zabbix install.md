# Mise en place d’une solution de supervision – Zabbix

Dans le cadre de l’infrastructure réseau du projet BTS SIO (épreuve E6), la mise en place d’une solution de supervision était nécessaire afin de :

```
- Surveiller l’état des serveurs (Linux / Windows)
- Superviser les performances (CPU, RAM, disque, réseau)
- Détecter les anomalies et indisponibilités
- Centraliser les métriques en temps réel via une interface graphique
```

**Version : Zabbix 6.4 LTS**

## A) Installation Zabbix 6.4 LTS

Commandes :
```
sudo apt update
sudo apt install -y wget curl ca-certificates gnupg2

cd /root
wget https://repo.zabbix.com/zabbix/6.4/debian/pool/main/z/zabbix-release/zabbix-release_latest_6.4+debian12_all.deb
sudo dpkg -i zabbix-release_latest_6.4+debian12_all.deb
sudo apt update

sudo apt install -y \
mariadb-server \
zabbix-server-mysql \
zabbix-frontend-php \
zabbix-apache-conf \
zabbix-sql-scripts \
zabbix-agent
```
## B) Base de données

Commande  :
`sudo systemctl enable --now mariadb`

Lancer :
```
sudo mysql <<EOF
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'ZabbixPass2026!';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
SET GLOBAL log_bin_trust_function_creators = 1;
FLUSH PRIVILEGES;
EOF
```

Puis :
`zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql -uzabbix -p zabbix`

`sudo mysql -e "SET GLOBAL log_bin_trust_function_creators = 0;"`

## C) Config Zabbix Server

`sudo nano /etc/zabbix/zabbix_server.conf`

Ajoute / modifie : (Faire Ctrl + W pour recherche)
```
DBPassword=ZabbixPass2026!
```

## D) Fix timezone PHP

```
sudo sed -i 's#;date.timezone =#date.timezone = Europe/Paris#' /etc/php/*/apache2/php.ini
```

## E) Activation services

```
sudo a2enconf zabbix
sudo systemctl enable --now zabbix-server zabbix-agent apache2
sudo systemctl restart zabbix-server zabbix-agent apache2
```

# 🌐 Accès final
`http://192.168.50.3/zabbix`

![[Pasted image 20260213122355.png]]
Defaut user 
	Admin
	zabbix