### ☁️ **Configuration et Gestion de Cloudflare**

Ce document décrit les étapes de mise en place et de configuration de **Cloudflare** pour la protection, l’optimisation et la gestion du trafic web d’un site Internet.  
Il présente la configuration du **DNS via Cloudflare**, l’activation des services de **sécurité (pare-feu, SSL/TLS)**, la **mise en cache du contenu** ainsi que les options d’optimisation des performances pour améliorer la disponibilité et la vitesse du site.

Installation *Cloudflared* :

```
wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb

sudo dpkg -i cloudflared-linux-amd64.deb

cloudflared --version
```

Pour lancer le tunnel du site à Cloud :

	sudo cloudflared tunnel --url http://192.168.30.2

Un URL dit "temporaire" devrait apparaitre : 
![[Pasted image 20251012172539.png]]
Attention, celui-ci change à chaque redémarrage de la machine. 
La commande de relance tunnel sera à faire.