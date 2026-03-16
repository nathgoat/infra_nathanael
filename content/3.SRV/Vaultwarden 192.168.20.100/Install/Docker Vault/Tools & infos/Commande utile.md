## 🧰 Administration rapide

Quelques commandes utiles :

# Sauvegarder les données 
sudo tar czvf /opt/vaultwarden/backup/vaultwarden-$(date +%F).tar.gz /opt/vaultwarden/data  

# Mettre à jour 
sudo docker-compose pull 
sudo docker-compose up -d`