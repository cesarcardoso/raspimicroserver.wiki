# Instalação do Nextcloud

## Pré-requisitos

Quando o Raspi voltar, entre de novo via SSH em raspberrypi.local (ou o nome que você escolher) e comece a configurar.

Começando pelos pacotes mais básicos...

```
sudo apt-get install nginx openssl ssl-cert curl libapr1 libtool curl libcurl4-openssl-dev memcached varnish
```

...passando pelo PHP 7...

```
sudo apt-get install php7.0-fpm php7.0-mysql php7.0-common php7.0-gd php7.0-json php7.0-cli php7.0-curl php7.0-xml php7.0-zip php7.0-mbstring
```
...e terminando no MariaDB.

```
sudo apt-get install -y mariadb-server mariadb-client
```

Configurando o MariaDB com o script de segurança...

```
sudo mysql_secure_installation
```

...e a criação do banco com o usuário nextcloud (anote a senha!)

```
sudo mysql -u root -p
CREATE DATABASE nextcloud;
CREATE USER 'nextcloud'@'localhost' IDENTIFIED BY 'SecurePassword';
GRANT ALL PRIVILEGES ON nextcloud.* TO 'nextcloud'@'localhost';
FLUSH PRIVILEGES;
```

Crie e proteja o certificado (está auto-assinado, mas nada impede de usar o Let's Encrypt):

```
sudo openssl req $@ -new -x509 -days 730 -nodes -out /etc/nginx/cert.pem -keyout /etc/nginx/cert.key
sudo chmod 600 /etc/nginx/cert.pem
sudo chmod 600 /etc/nginx/cert.key
```