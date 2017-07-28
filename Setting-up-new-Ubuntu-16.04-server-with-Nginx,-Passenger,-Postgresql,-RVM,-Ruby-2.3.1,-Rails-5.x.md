## Installing Git, htop, curl, and required libs

```
sudo apt-get -y install curl git-core python-software-properties htop git-core curl build-essential zlib1g-dev libssl-dev libreadline6-dev libcurl4-openssl-dev
```

### Imagemagick
```
sudo apt-get install libmagickwand-dev imagemagick
```
### Postfix only if you need to use your server to send out the email
```
sudo apt-get -y install telnet postfix # select all default options
```

### Nodejs
```
sudo apt-get install nodejs
sudo apt install nodejs-legacy
```
### Postgresql
```
sudo apt-get -y install postgresql libpq-dev
```
It's a good practice to add password to the postgres user:

Login to database console with user postgres
```
\password 
```
``` \q``` to exit the postgres console.

Create a database user rather using postgres user, usually the user(in this case `deployer`) you will be using in your rails app:
`sudo -u postgres psql`
```
create user deployer with password 'secret';
ALTER USER deployer CREATEDB;
```

## Create a Unix User:

```
sudo adduser deployer --ingroup admin
```
Fill in all user's information.

Login to the deployer user:
```
sudo su deployer
```

## Installing RVM, Ruby, Rails, Nginx + Passenger
### RVM
```
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3

curl -sSL https://get.rvm.io | bash -s stable
```
Reload `.bash_profile` by running: `source ~/.bash_profile`.

### Ruby
```
rvm install 2.3.1
rvm use --default 2.3.1
rvm rubygems current
```

### Rails

```
gem install rake
gem install bundler
gem install rails
```

### Nginx + Passenger

Refer to [Basic nginx setup and configure with passenger](https://github.com/somethvictory/wiki/wiki/Basic-nginx-setup-and-configure-with-passenger).




