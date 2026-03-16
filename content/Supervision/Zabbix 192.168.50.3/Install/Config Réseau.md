auto lo
iface lo inet loopback

auto enp3s0
iface enp3s0 inet static
    address 192.168.50.3
    netmask 255.255.255.0
    gateway 192.168.50.1
    dns-nameservers 8.8.8.8 1.1.1.1