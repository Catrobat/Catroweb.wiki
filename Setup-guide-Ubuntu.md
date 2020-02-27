# Setup Guide Ubuntu

1. Download and install **Ubuntu** from [here.](http://www.ubuntu.com/) You need Ubuntu 18.04.1 or higher to install MariaDb from apt in order for this step to work smoothely!

_Optional you might want to update your OS version first:_
_If you have already a 18.04.0 ubuntu lts system you have to upgrade to the current version 18.04.3:_
  ```
sudo apt update
sudo apt upgrade
sudo do-release-upgrade
  ```
_(if this command fails, you have to open the file /etc/update-manager/release-upgrades with sudo rights and change promt=lts to promt=normal)_
_Follow the installation guide (several times pressing y)_

2. **Install**: 
  ```
sudo apt update
sudo apt upgrade
sudo apt install php7.3-common php7.3-ldap php7.3-cli php7.3-curl php7.3-sqlite3 php7.3-intl php-apcu php-imagick php-mbstring php-gettext git curl php-xdebug
sudo apt install apache2
sudo apt install npm ruby ruby-dev grunt mariadb-server phpmyadmin
  ```
If php7.3 is not available add the following repo and try again. (Choose #2)
```
sudo add-apt-repository ppa:ondrej/php 
```
If you are using Ubuntu 19.10: Due to security reasons Ubuntu 19.10 has removed phpmyadmin, so you have to add the repository manually:
  ```
 sudo add-apt-repository ppa:phpmyadmin/ppa
 sudo apt update
 sudo apt install npm ruby ruby-dev grunt mariadb-server phpmyadmin
  ```

At the moment use: In the future: https://github.com/sass/sassc-ruby#readme
  ```
  sudo gem install sass
  ```
Not now!!! but hopefully in the future: https://github.com/sass/sassc-ruby#readme


3. Configure and **set up MariaDb and Phpmyadmin**: 
 
- phpmyadmin settings:  
   - choose apache2  (**check it with 'space'** (if there is no * it is  **NOT** checked!,))  
   - choose dbconfig yes
  ```
  sudo phpenmod mbstring
  sudo systemctl restart apache2
  sudo mysql
  update mysql.user set plugin='' where user='root';
  update mysql.user set password=password('root') where user='root';
  FLUSH PRIVILEGES;
  ```
  Now you should be able to login to phpMyAdmin with **username**: root **passsword**: 'root'
  Replace 'root' with whatever you want.

4. **Setup git** name and email:
  ```
  git config --global user.name "user_name"
  git config --global user.email "email_id"
  ```
4. Go to https://github.com/Catrobat/Catroweb-Symfony.git and fork the repository
5. **Setup Catroweb**:
  ```
  git clone <your-forked-repo>
  cd Catroweb-Symfony
  git remote add catroweb https://github.com/Catrobat/Catroweb-Symfony.git
  git checkout develop
  git pull catroweb develop
  curl -sS https://getcomposer.org/installer | php
  ``` 
  Login to http://localhost/phpmyadmin create a database called "symfony" 
  (The name does not matter, but also change it in the parameter.yml files)
  Create your local parameters.yml files based on the dist versions
  ```
  cp config/packages/parameters.yml.dist config/packages/parameters.yml
  cp config/packages/test/parameters.yml.dist config/packages/test/parameters.yml
  cp config/packages/dev/parameters.yml.dist config/packages/dev/parameters.yml
  echo -e 'APP_ENV=dev\nSECURE_SCHEME="http"' > .env.local
  echo 'SECURE_SCHEME="http"' > .env.test.local
  echo 'SECURE_SCHEME="http"' > .env.dev.local
  ```
  Update your local parameters.yml files (in config/packages, config/packages/dev/) with the one you can find [here.](https://confluence.catrob.at/display/CATWEB/Parameters)
  !! Use your database password !!! when updating the parameters.yml file

Update nodejs:
Download latest stable [here](https://nodejs.org/en/) and follow all points of the installation guide [here.](https://github.com/nodejs/help/wiki/Installation).
Hint: You must set VERSION=v??.??.? to the the version you have downloaded!
Change with the same console back to the Catroweb-Symfony folder: 
  ```
  sudo npm install npm@latest -g
  npm i ajv
  sudo npm install grunt --save-dev
 ```
If you get errors with npm, fix them as it is shown in the console with sudo npm audit fix / sudo npm audit fix --force
 ```
  sudo npm install
  sudo npm install grunt
  php composer.phar install
  php bin/console catrobat:reset --hard
  sudo grunt
  ```

6. **Setup Apache**:
  ```
  sudo ln -s <absolute path to the symfony public directory> /var/www/catroweb
  sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/catroweb.conf
  ```
   Edit the catroweb.conf file
  ```
  sudo gedit /etc/apache2/sites-available/catroweb.conf
  ```
to look like this:
  ```
        ...
 
	ServerName catroweb 
	ServerAdmin webmaster@localhost 
	DocumentRoot /var/www/catroweb 
	<Directory /var/www/catroweb> 
		DirectoryIndex /index.php 
		FallbackResource /index.php 
	</Directory>
        SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1
        ...
  ```

  Add at the top of the hosts file:
  > 127.0.0.1                                  catroweb
  ```
  sudo gedit /etc/hosts
  ```
  Then set the correct configuration and restart apache2
  ```
  sudo a2dissite 000-default.conf
  sudo a2ensite catroweb.conf
  sudo service apache2 restart
  ```
  
7.  We test with Headless Chrome, so **install Google Chrome** from [here.](https://www.google.com/intl/deSet permissions gALL/chrome/)

8. Go to the root of the project and execute the to **set permissions**:
 
  ```
  rm -rf var/cache/*
  rm -rf var/log/*
  HTTPDUSER=`ps aux | grep -E '[a]pache|[h]ttpd|[_]www|[w]ww-data|[n]ginx' | grep -v root | head -1 | cut -d\  -f1`
  sudo setfacl -R -m u:"$HTTPDUSER":rwX -m u:`whoami`:rwX var/cache var/log 
  sudo setfacl -dR -m u:"$HTTPDUSER":rwX -m u:`whoami`:rwX var/cache var/log 
  chmod o+w public/resources/ -R
  chmod o+w+x tests/behat/sqlite/ -R
  chmod -R 777 ./tests/testdata/DataFixtures/
  ```