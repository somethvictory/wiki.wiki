```
server {
  listen 80;
  server_name default _;
  root /var/www/estatedraw-v2/current/public;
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