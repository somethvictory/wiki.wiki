# Basic nginx setup and configure with passenger.

### Installation 
```
sudo apt-get install libpcre3 libpcre3-dev
# => Nginx regex syntax recognition
```

```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7
sudo apt-get install -y apt-transport-https ca-certificates
# => Install PGP key and add HTTPS support for APT

sudo sh -c 'echo deb https://oss-binaries.phusionpassenger.com/apt/passenger xenial main > /etc/apt/sources.list.d/passenger.list'

sudo apt-get update
# => Add APT repository


sudo apt-get install -y nginx-extras passenger
# => Install Passenger + Nginx
```

### Global setting

inside /etc/nginx/nginx.conf, paste the content below:

```
user www-data;
worker_processes auto;
pid /run/nginx.pid;

events {
        worker_connections  768;
}

http {
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;
    passenger_debug_log_file /var/log/passenger.log;

    include /etc/nginx/passenger.conf;
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

### HTTP server setting

inside /etc/nginx/sites-enabled/my-app, paste the content below:

```
server {
  listen 80;
  server_name default _;
  root /var/www/my-app/current/public;
  client_max_body_size  10M;

  location / {
    passenger_enabled on;
    rails_env production;
  }

  location ~ \.(js|css|png|jpg|jpeg|gif|ico|html)$ {
    expires max;
    gzip_static on;
    add_header Cache-Control public;
    break;
  }

  location ^~ /assets/ {
    gzip_static on;
    expires max;
    add_header Cache-Control public;
  }

  # Drop requests to non-rails requests
  location ~ \.(aspx|php|jsp|cgi|asp) {
    return 410;
   }
}
```

### HTTPs server setting

inside /etc/nginx/sites-enabled/my-app, paste the content below:

```
client_max_body_size 10M;

server {
   listen      80 default_server;
   server_name default _;
   return 301 https://$host$request_uri;
}

server {
  listen  443;
  server_name default _;

  ssl   on;
  ssl_certificate     /var/www/my-app/my-app.crt;
  ssl_certificate_key /var/www/my-app/my-app.key;

  root /var/www/my-app/current/public;

  location / {
    passenger_enabled on;
    rails_env production;
  }

  location ~ \.(eot|ttf|woff|woff2)$ {
    add_header Access-Control-Allow-Origin *;
  }

  location ^~ /assets/ {
    gzip_static on;
    expires max;
    add_header Cache-Control public;
  }

  # Drop requests to non-rails requests
  location ~ \.(aspx|php|jsp|cgi|asp) {
    return 410;
  }
}
```