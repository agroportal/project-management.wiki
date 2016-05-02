# Install GUI environment in local

Installation done on Ubuntu 14.04

## Install ruby 2.2

```bash
sudo update-alternatives --config ruby

# Install ruby 2.2

sudo apt-add-repository ppa:brightbox/ruby-ng
sudo apt-get update
sudo apt-get install ruby2.2 ruby2.2-dev

sudo update-alternatives --config ruby
sudo update-alternatives --install /usr/bin/ruby ruby /usr/bin/ruby2.2 10

# Install rails and bundler
sudo apt-get install rails 
gem install bundler
```

## Install the environment

```bash
sudo apt-get install libxml2
sudo apt-get install libxml2-dev
sudo apt-get install nodejs 
sudo apt-get install memcached
	
sudo apt-get install mysql-server
sudo apt-get install mysql-client
sudo apt-get install libmysqlclient-dev 

mysql -u root -p
  create user 'bp_ui'@'localhost' identified by 'bioportalui';
  create database bioportal_ui;
  grant all on bioportal_ui.* to 'bp_ui'@'localhost';
		 
git clone https://github.com/sifrproject/bioportal_web_ui.git

# Add the file that defines the BioPortal texts
 cp config/locales/en.rb.sample config/locales/en.rb

# Add the database configuration file
cp config/database.yml.sample config/database.yml

# Edit database.yml to make it uses the good login
nano config/database.yml
development:
  adapter: mysql
  encoding: utf8
  database: bioportal_ui
  username: bp_ui
  password: bioportalui
  host: localhost

# Add the config file
cp config/bioportal_config_env.rb.sample config/bioportal_config_development.rb

nano config/bioportal_config_development.rb
# Change the following parameters with yours
$API_KEY = ""
$REST_URL = "http://data.stageportal.lirmm.fr"
$ANNOTATOR_URL = "http://services.stageportal.lirmm.fr/annotator"

# Install gems dependencies
bundle install
	
# Create db
rake db:migrate

# Precompile assets (js, css, images)
rake assets:precompile

# Run it
rails s
```