Commencer par vérifier le statue SSH

	systemctl status ssh

**cd /etc/ssh/**
**nano sshd_config**

Activé les prompt suivant :

	Port 45222
	PermitRootLogin yes
	PasswordAuthentication yes

Puis : 

	systemctl reload ssh