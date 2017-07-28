```
server {
  listen  443;
  server_name _ default;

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