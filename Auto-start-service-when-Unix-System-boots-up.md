Navigate to `/etc/init.d`.

Create a new service file to run on boot(in this case, nginx):

```
sudo vim nginx.sh
```

In nginx.sh:
```
#!/bin/bash
sudo /opt/nginx/sbin/nginx
```

Make the file executable and update it to make changes
```
sudo chmod +x /etc/init.d/nginx.sh
sudo update-rc.d nginx.sh defaults
```