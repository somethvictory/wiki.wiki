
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