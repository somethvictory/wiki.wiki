# Automate deployment with Capistrano 3, Rails 4, Ruby 2.2.0, Passenger, Nginx

Assume that you already have a Rails app, called `test_app`, and [follow our server setup](https://github.com/rotati/wiki/wiki/Setting-up-new-Ubuntu-14.04-server-with-Nginx,-Passenger,-Postgresql,-RVM,-Ruby,-Rails). This document is aiming to deploy to **Staging** environment, but it should be fine to apply with **Production** environment.

Add these lines to your application's Gemfile:

```
group :development do
  gem 'capistrano-rails', '~> 1.1.1'
  gem 'capistrano-passenger'
  gem 'capistrano-rvm'
end
```

The `capistrano-rails` gem will install `capistrano` and `capistrano-bundle`. And will be responsible for `bundle install`, `rake db:migrate`, and `rake assets:precompile` for us. 

The `capistrano-passenger` gem will be responsible for restarting the rails app itself after everything is deployed.

The `capistrano-rvm` gem will be responsible for setting up your ruby version, and telling which path of your ruby, and where other command should be run.

In your terminal window, run the following command:

```
bundle install
bundle exec cap install
```

This creates the following files:

```
├── Capfile
├── config
│   ├── deploy
│   │   ├── production.rb
│   │   └── staging.rb
│   └── deploy.rb
└── lib
    └── capistrano
            └── tasks
```


In the `Capfile` file, add these lines of code:

```
require 'capistrano/rvm'
require 'capistrano/passenger'
require 'capistrano/rails'
```

In the `config/deploy/staging.rb`, add these lines of code:

```
set :stage, :staging
server 'test_app.rotati.com', user: 'deployer', roles: %w{app web db}
```

The `set :stage, :staging` tells **capistrano** that we are running the deployment on **staging** environment.

The `server 'test_app.rotati.com', user: 'deployer', roles: %w{app web db}` tells **capistrano** that we are using a user **deployer** to **ssh** to **test_app.rotati.com** server.

You have to make sure that the **deployer** user has authorise to ssh to the server.

You could replace **test_app.rotati.com** with your server public IP if you don't have any domain or subdomain yet.


In the `config/deploy.rb` file replace all the content with these lines:

```
lock '3.4.0'

set :application, 'test_app'
set :repo_url, "git@github.com:rotati/#{fetch(:application)}.git"

ask :branch, `git rev-parse --abbrev-ref HEAD`.chomp

set :deploy_to, "/var/www/#{fetch(:application)}"

set :linked_dirs, fetch(:linked_dirs, []).push('log', 'tmp/pids', 'tmp/cache', 'tmp/sockets')
set :linked_files, fetch(:linked_files, []).push('.env')

set :scm, :git

set :pty, true

set :keep_releases, 5

namespace :deploy do

  task :cleanup_assets do
    on roles :all do
      execute "cd #{release_path}/ && ~/.rvm/bin/rvm default do bundle exec rake assets:clobber RAILS_ENV=#{fetch(:stage)}"
    end
  end

  before :updated, :cleanup_assets
end

```

Let go through the codes line by line:

* `lock '3.4.0'` use capistrano version 3.4.0

* `set :application, 'test_app'` create a setting called `application` with the value of `test_app`, which is our appilcation name

* `set :repo_url, "git@github.com:rotati/#{fetch(:application)}.git"` tells capistrano where the repo of our app is, the `fetch(:application)` takes the advance of the `:application` setting we set earlier, and will return the value of `test_app`

* ``ask :branch, `git rev-parse --abbrev-ref HEAD`.chomp`` will require user input of the branch name they want to deploy, if enter a blank, the current working HEAD will be picked to be deployed

* `set :deploy_to, "/var/www/#{fetch(:application)}"` tells capistrano where the application should be store in the remote server

* `set :linked_dirs, fetch(:linked_dirs, []).push('log', 'tmp/pids', 'tmp/cache', 'tmp/sockets')` creates shared directories to be used among all the releases, in this case `tmp/pids/`, 'tmp/cache/' 'tmp/sockets/'

* `set :linked_files, fetch(:linked_files, []).push('.env')` creates shared files to be used among all the releases, in this case `.env`

* `set :scm, :git` tells capistrano that we are using **Git** as a source control management.

* `set :pty, true` prompts the password input into local terminal, once the server process requires password

* `set :keep_releases, 5` keeps last 5 references of the deployment.

* `task :cleanup_assets` creates a new capistrano task under `:deploy` namespace to be used later.

* `before :updated, :cleanup_assets` tells capistrano to run the `:cleanup_assets` task we created earlier before the code in the server is updated.


With all the config in place, you could deploy your rails app using capistrano now.

(On your local computer) Navigate to your project directory:

```
cd /var/www/test_app
```

Then run:

```
cap staging deploy
```

The `cap staging deploy` does the following actions:

1. ssh to your remote server using **deployer** user with the **test_app.rotati.com** or IP provided in the **config/staging.rb**
2. Navigate into the **/var/www/test_app** as you specified in the **deploy_to** setting
3. Create 3 folders inside **/var/www/test_app**, **current**, **shared**, **releases**
4. Pull or clone latest version from 'git@github.com:rotati/test_app}.git' as you specified in the **repo_url** setting and store it in the **releases** directory
5. Set ruby version as specified in `.ruby-version`
6. Run **bundle install**
7. Run **rake db:migrate** with **stage** setting, in this case **staging**
8. Run **rake assets:clobber**, **rake assets:clean** and **rake assets:precompile** with **stage** setting, in this case **staging**
9. Run **touch tmp/restart.txt**
10. Create symlink from the latest version inside **releases** directory to **current** directory

It's almost done! There is another thing needed to be changed in the nginx.conf.

```
sudo vim /opt/nginx/conf/nginx.conf
```
Under `location /` and `location ^~ /assets/`

```
location / {
        root /var/www/test_app/public;
        passenger_enabled on;
        rails_env staging;
      }

location ^~ /assets/ {
        root /var/www/test_app/public;
        gzip_static on;
        expires max;
        add_header Cache-Control public;
      }
```

Update `root /var/www/test_app/public` to `root /var/www/test_app/current/public`

Then restart nginx service
```
sudo kill $(cat /opt/nginx/logs/nginx.pid)
sudo /opt/nginx/sbin/nginx
```

Go to your browser and refresh the page, and that's it!