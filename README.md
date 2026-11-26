# Red-hat-modulo-8
comandos del modulo 8
##### PRACTICA 1 #####
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf -y install docker-ce docker-ce-cli containerd.io
sudo systemctl enable --now docker
sudo docker --version
sudo docker pull nginx
sudo docker images
sudo mkdir -p /home/website
cat > ~/index.html <<'EOF'
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Practica 1</title>
</head>
<body>
  <h1>Isaac Castillo</h1>
  <h2>Matricula: 2026-1160</h2>
</body>
</html>
EOF
sudo cp ~/index.html /home/website/
sudo docker run -d --name mi-nginx -p 8888:80 -v /home/website:/usr/share/nginx/html:Z nginx
sudo docker ps


##### PRACTICA 2 #####
sudo docker volume create portainer_data
sudo docker pull portainer/portainer-ce:lts
sudo docker run -d -p 8000:8000 -p 9443:9443 --name portainer \
  --restart=always \
  --security-opt label=disable \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce:lts
sudo docker ps
sudo docker logs portainer 2>&1 | grep -i token
# (Navegador: https://127.0.0.1:9443 -> crear admin con el setup token -> Containers -> detener mi-nginx)
sudo docker ps -a


##### PRACTICA 3 #####
sudo dnf -y install docker-compose-plugin
sudo docker compose version
mkdir -p ~/wordpress && cd ~/wordpress
cat > docker-compose.yml <<'EOF'
services:
  db:
    image: mysql:8.0
    container_name: wp-db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: RootPass2026
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: WpPass2026
    volumes:
      - db_data:/var/lib/mysql

  wordpress:
    image: wordpress:latest
    container_name: wp-app
    restart: always
    depends_on:
      - db
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: WpPass2026
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wp_data:/var/www/html

volumes:
  db_data:
  wp_data:
EOF
cat docker-compose.yml
sudo docker compose up -d
sudo docker compose ps
# (Navegador: http://127.0.0.1:8080 -> configurar WordPress)
