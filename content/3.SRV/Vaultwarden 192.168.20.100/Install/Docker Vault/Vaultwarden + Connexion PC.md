### 🔐 **Vaultwarden**

**Vaultwarden** est une implémentation légère et auto-hébergée du gestionnaire de mots de passe **Bitwarden**.  
Elle permet de stocker, synchroniser et partager de manière sécurisée les **identifiants, notes et données sensibles** sur son propre serveur, sans dépendre d’un service cloud externe.  
C’est une solution idéale pour les environnements souhaitant **contrôler leurs données** tout en profitant d’une **interface moderne et multiplateforme**.

On va le faire en Docker 
Commencer par 

	sudo apt update
	sudo apt install -y docker.io docker-compose
	sudo systemctl enable docker --now

Crée le dossier : 

	sudo mkdir -p /opt/vaultwarden/{data,backup}
	cd /opt/vaultwarden

Puis aller dans

	sudo nano docker-compose.yml

Et édit le fichier;
Ajouter :
```
version: "3"

services:
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    restart: unless-stopped
    ports:
      - 8080:80
    volumes:
      - ./data:/data
    environment:
      - WEBSOCKET_ENABLED=true
      - SIGNUPS_ALLOWED=false
      - ADMIN_TOKEN=change_this_admin_token
```

⚠️ Remplace `change_this_admin_token` par un mot de passe fort (tu en auras besoin pour l’interface admin). J'ai mis "goodlife49/"

Démarrer le service avec :

	sudo docker-compose up -d

![[Pasted image 20251017113356.png]]
C'est good

Ensuite entrer http://192.168.20.100:8080/admin
![[Pasted image 20251017113517.png]]
Puis le MDP goodlife49/

Venir ajouter l'adresse mail sur PC
![[Pasted image 20251017122249.png]]
Ensuite crée un compte Bitwarden avec l'adresse mail : texiernathanael1507@gmail.com
![[Pasted image 20251017122354.png]]
Et ajouter l'URL serveur Vaultwarden : http://192.168.20.100:8080 et crée un mot de passe à précieusement garder, le mien est dans Infos de l'Obsidian