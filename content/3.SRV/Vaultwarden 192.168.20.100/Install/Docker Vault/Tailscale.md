### 🌐 **Tailscale**

**Tailscale** est un outil de mise en réseau privée (VPN maillé) basé sur le protocole **WireGuard**.  
Il permet de connecter facilement plusieurs appareils à travers Internet comme s’ils étaient sur le **même réseau local**, sans configuration complexe de pare-feu ou de redirection de ports.  
Tailscale offre une solution **sécurisée, rapide et simple** pour accéder à distance à ses serveurs, services ou applications internes.

Commence par l'Install :

	curl -fsSL https://tailscale.com/install.sh | sh
	sudo systemctl enable --now tailscaled

Ensuite lance Tailscale 

	sudo tailscale up
	
Cela ouvrira une URL à copier/coller dans un navigateur.
Tu peux te connecter avec un compte Google, GitHub, Microsoft, etc.

![[Pasted image 20251017114523.png]]
Se connecter avec le compte : texiernathanael1507@gmail.com 
Faire de même pour le téléphone

Faire : 

	tailscale ip -4

Vérif de l'IP privée donner par Tailscale 
![[Pasted image 20251017114549.png]]
ici **100.92.35.120**