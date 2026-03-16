cd /etc/network/
nano interfaces

 auto ens33
 iface ens33 inet static
 
    address 192.168.30.100
    netmask 255.255.255.0
    gateway 192.168.30.253 (VIP CARP)
    dns-nameservers 192.168.20.2 8.8.8.8

systemctl restart networking