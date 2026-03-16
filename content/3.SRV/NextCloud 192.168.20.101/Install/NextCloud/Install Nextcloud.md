##### **Nextcloud ☁️**

Nextcloud est une **plateforme de cloud privé** qui permet aux organisations et aux utilisateurs de **stocker, synchroniser et partager leurs fichiers** de manière sécurisée 🔒.  
Au-delà du simple stockage, il propose un **écosystème complet d’outils collaboratifs** : édition de documents en ligne, gestion de calendrier , contacts  et messagerie intégrée.  
Accessible sur **ordinateur et mobile *, Nextcloud offre une **flexibilité maximale** tout en garantissant la **protection des données personnelles**, grâce à son architecture open-source.  
Son **logo cloud ☁️** reflète sa mission : centraliser vos informations dans un environnement **fiable, sécurisé et facilement accessible**.

On commence par installer tout les paquets nécessaire à NextCloud 

	MariaDB
	Apache2
	Nextcloud

Avec la commande suivante :

```
sudo apt install -y apache2 mariadb-server unzip wget \
php php-mysql libapache2-mod-php php-gd php-xml php-curl php-zip php-mbstring php-intl php-bcmath php-gmp
```

Ensuite, rentrer sur MariaDB avec

	sudo mysql -u root -p

```
CREATE DATABASE nextcloud CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE USER 'nextclouduser'@'localhost' IDENTIFIED BY 'goodlife49';
GRANT ALL PRIVILEGES ON nextcloud.* TO 'nextclouduser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```
![[Pasted image 20251027100656.png]]
Le bloc est crée sur la BDD

### NextCloud 

On va enfin pouvoir passer à l'installation de Nexcloud maintenant que notre BDD est en place pour l'accueillir 

Commande de déploiement :
```
cd /var/www/
sudo wget https://download.nextcloud.com/server/releases/latest.tar.bz2
sudo tar -xjf latest.tar.bz2
sudo chown -R www-data:www-data nextcloud
sudo chmod -R 755 nextcloud
```

Puis :
```
sudo apt install -y snapd
sudo snap install core
sudo snap install nextcloud
```
Puis donner les droits :
```
sudo chown -R www-data:www-data /var/www/nextcloud
sudo chmod -R 755 /var/www/nextcloud
```

#### Configuration Apache2 
Commence par aller dans le fichier :

	sudo nano /etc/apache2/sites-available/nextcloud.conf

Puis coller ceci : 
Qui est la configuration réseau pour Nextcloud depuis Apache2

```
<VirtualHost *:80>
    ServerName cloud.local
    DocumentRoot /var/www/nextcloud

    <Directory /var/www/nextcloud/>
        Require all granted
        AllowOverride All
        Options FollowSymLinks MultiViews
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/nextcloud_error.log
    CustomLog ${APACHE_LOG_DIR}/nextcloud_access.log combined
</VirtualHost>
```

Commande grouper d'activation :
```
sudo a2ensite nextcloud.conf
sudo a2enmod rewrite headers env dir mime
sudo systemctl restart apache2
sudo a2dissite 000-default.conf
sudo systemctl reload apache2
```

Nous y voila enfin! 
![[Pasted image 20251027103135.png]]
NextCloud est déployer

### Configuration 
On va configurer l'interface NextCloud 
![[Pasted image 20251027110822.png]]
Puis renseigner plus bas la BDD
![[Pasted image 20251027111550.png]]
L'installation commence, ne pas fermer la page!
![[Pasted image 20251027111619.png]]

Possibilités de cocher toutes les cases au besoin, puis Installer 
![[Pasted image 20251027112003.png]]