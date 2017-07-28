# Basic nginx setup and configure with passenger.

### Installation 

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