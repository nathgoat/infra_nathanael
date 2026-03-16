cd /etc/network/
nano interfaces

 auto ens33
 iface ens33 inet static
 
    address 192.168.20.102
    netmask 255.255.255.0
    gateway 192.168.20.253 (VIP CARP)
    dns-nameservers 192.168.20.2 8.8.8.8

Puis cd /etc/ssh/sshd_config 
Activer les règles 


systemctl daemon-reload (pour charger unité en cas erreur)
systemctl restart networking

(Si problème port ufw)
```
sudo ufw allow 45222/tcp  
sudo ufw reload
```