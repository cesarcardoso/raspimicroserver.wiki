# Instalação do Nextcloud

_*Esta página tem como base o guia de instalação de Ingo Fahrentholz: http://ifahrentholz.de/2016/install-nextcloud-on-raspberry/ . Dependendo do seu caso, você pode utilizar o [NextCloudPi](https://ownyourbits.com/2017/02/13/nextcloud-ready-raspberry-pi-image/) ou [o NextCloudPi como container Docker](https://ownyourbits.com/2017/06/08/nextcloudpi-docker-for-raspberry-pi/).*_

## Instalando os pacotes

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

## Configurações

Crie e proteja o certificado (está auto-assinado, mas nada impede de usar o Let's Encrypt):

```
sudo openssl req $@ -new -x509 -days 730 -nodes -out /etc/nginx/cert.pem -keyout /etc/nginx/cert.key
sudo chmod 600 /etc/nginx/cert.pem
sudo chmod 600 /etc/nginx/cert.key
```

Agora vamos fazer algumas mudanças em arquivos do NGINX e do PHP-FPM, então faça os backups dos arquivos existentes:
```
sudo mv /etc/nginx/sites-available/default /etc/nginx/sites-available/default_old
sudo cp /etc/php/7.0/fpm/php.ini /etc/php/7.0/fpm/php.ini-old
sudo cp /etc/php/7.0/fpm/pool.d/www.conf /etc/php/7.0/fpm/pool.d/www.conf-old
```

Crie o arquivo `/etc/nginx/sites-enabled/default` usando seu editor de texto preferido (o nano vem por padrão no Raspbian, mas sempre instalo o Vim) com este conteúdo, trocando IPaddress pelo nome do seu Raspi (esta parte contou com as dicas [deste comentário](http://ifahrentholz.de/2016/install-nextcloud-on-raspberry/#comment-3082425912)):

```
upstream php-handler {
    server unix:/run/php-fpm/php7.0-fpm.sock;
}

server {
    listen 80;
    server_name IPaddress;
    return 301 https://$server_name$request_uri; # enforce https
}

server {
    listen 443 ssl;
    server_name IPaddress;
    ssl_certificate /etc/nginx/cert.pem;
    ssl_certificate_key /etc/nginx/cert.key;
    # Path to the root of your installation
    root /var/www/nextcloud;
    client_max_body_size 1000M; # set max upload size
    fastcgi_buffers 64 4K;
    rewrite ^/caldav(.*)$ /remote.php/caldav$1 redirect;
    rewrite ^/carddav(.*)$ /remote.php/carddav$1 redirect;
    rewrite ^/webdav(.*)$ /remote.php/webdav$1 redirect;
    index index.php;
    error_page 403 /core/templates/403.php;
    error_page 404 /core/templates/404.php;
    location = /robots.txt {
        allow all;
        log_not_found off;
        access_log off;
    }
    location ~ ^/(?:\.htaccess|data|config|db_structure\.xml|README) {
        deny all;
    }
    location / {
        # The following 2 rules are only needed with webfinger
        rewrite ^/.well-known/host-meta /public.php?service=host-meta last;
        rewrite ^/.well-known/host-meta.json /public.php?service=host-meta-json last;
        rewrite ^/.well-known/carddav /remote.php/carddav/ redirect;
        rewrite ^/.well-known/caldav /remote.php/caldav/ redirect;
        rewrite ^(/core/doc/[^\/]+/)$ $1/index.html;
        try_files $uri $uri/ index.php;
    }
    location ~ \.php(?:$|/) {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
        fastcgi_param HTTPS on;
        fastcgi_pass unix:/run/php/php7.0-fpm.sock;
    }
    # Optional: set long EXPIRES header on static assets
    location ~* \.(?:jpg|jpeg|gif|bmp|ico|png|css|js|swf)$ {
         expires 30d;
         # Optional: Don't log access to assets
         access_log off;
    }
}
```

Edite `/etc/php/7.0/fpm/php.ini` com seu editor de texto preferido e:
- mude o valor de `upload_max_filesize` e `post_max_size`(em ambos os casos, eu uso 1000M)
- mude a linha `;cgi.fix_pathinfo=1` para `cgi.fix_pathinfo=0` (ou seja, mude o valor para 0 e tire o ponto-e-vírgula da frente)

Edite `/etc/php/7.0/fpm/pool.d/www.conf` e mude a linha iniciada por `listen=` para `listen=/run/php/php7.0-fpm.sock`.

Não é estritamente necessário no nosso caso, mas caso seja edite o arquivo `/etc/dphys-swapfile` e altere a linha `CONF_SWAPSIZE=100` para `CONF_SWAPSIZE=512`.

Reinicie o Raspi. Espere o computador estar acessível e volte a acessar via SSH.

## A instalação em si

A versão mais atual do Nextcloud, quando este wiki foi publicado, era a 12.0.3. *Sempre verifique [no site do Nextcloud](https://nextcloud.com/install/#instructions-server) qual a versão estável mais recente!*

```
sudo mkdir -p /var/www/nextcloud
sudo wget https://download.nextcloud.com/server/releases/nextcloud-12.0.3.tar.bz2
sudo tar xvf nextcloud-12.0.3.tar.bz2
sudo mv nextcloud/ /var/www/
sudo chown -R www-data:www-data /var/www
rm -rf nextcloud nextcloud-12.0.3.tar.bz2
```

_*Siga para [Pós-Instalação](https://github.com/cesarcardoso/raspimicroserver/wiki/P%C3%B3s-instala%C3%A7%C3%A3o)*_