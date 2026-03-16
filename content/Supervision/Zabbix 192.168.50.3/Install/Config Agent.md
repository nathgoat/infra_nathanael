Install agent serveur distant 
```
wget https://repo.zabbix.com/zabbix/6.4/debian/pool/main/z/zabbix-release/zabbix-release_6.4-1+debian12_all.deb
sudo dpkg -i zabbix-release_6.4-1+debian12_all.deb
sudo apt update
sudo apt install zabbix-agent
```

Puis config Agent :
```
sudo nano /etc/zabbix/zabbix_agentd.conf
```

A modifier :
Server=IP_ZABBIX,127.0.0.1
ServerActive=IP_ZABBIX  
Hostname= nom de la machine supervisé 

Vérif statue : 
```
sudo systemctl status zabbix-agent
```

Zabbix use port 10050, il faut donc l'ouvrir avec ufw sur les machines 
```
sudo ufw allow 10050/tcp
```

Test de connectivité : 
```
zabbix_get -s 192.168.20.102 -k agent.ping
```

Création de l'hôte glpi
![[Pasted image 20260222190907.png]]