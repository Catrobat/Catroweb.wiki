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
sudo add-apt-repository ppa:ondrej/php 
sudo apt update
sudo apt install php7.4-common php7.4-ldap php7.4-cli php7.4-curl php7.4-intl php-apcu php-imagick php-mbstring php-gettext git curl php-xdebug
sudo apt install apache2
sudo apt install ruby ruby-dev grunt pigz
sudo apt upgrade
  ```

Install newest version of mariadb:
https://computingforgeeks.com/install-mariadb-10-on-ubuntu-18-04-and-centos-7/
```
sudo apt-get install software-properties-common
sudo apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xF1656F24C74CD1D8
sudo add-apt-repository "deb [arch=amd64,arm64,ppc64el] http://mariadb.mirror.liquidtelecom.com/repo/10.4/ubuntu $(lsb_release -cs) main"
sudo apt update
sudo apt -y install mariadb-server mariadb-client
```

Install phpmyadmin
```
 sudo apt install phpmyadmin
```

If you are using Ubuntu 19.10: Due to security reasons Ubuntu 19.10 has removed phpmyadmin, so you have to add the repository manually:
  ```
 sudo add-apt-repository ppa:phpmyadmin/ppa
 sudo apt update
 sudo apt install phpmyadmin
  ```

If php admin has errors, just run:
```
sudo sed -i "s/|\s*\((count(\$analyzed_sql_results\['select_expr'\]\)/| (\1)/g" /usr/share/phpmyadmin/libraries/sql.lib.php
```

At the moment use: In the future: https://github.com/sass/sassc-ruby#readme
  ```
  sudo gem install sass
  ```
Not now!!! but hopefully in the future: https://github.com/sass/sassc-ruby#readme


Installing NPM and newest version of node
```
sudo apt install npm
npm install -g n
n stable
```
If you get permission errors run the following command and try again
```
sudo chown -R $(whoami) /usr/local
```

3. Configure and **set up MariaDb and Phpmyadmin**: 
 
- db/phpmyadmin settings + db creation:  
   - choose apache2  (**check it with 'space'** (if there is no * it is  **NOT** checked!,))  
   - choose dbconfig yes
  ```
  sudo phpenmod mbstring
  sudo systemctl restart apache2
  sudo mysql
  update mysql.user set plugin='' where user='root';
  update mysql.user set password=password('root') where user='root';
  FLUSH PRIVILEGES;
  create database catroweb_test;
  create database catroweb_dev;
  exit
  ```
  Now you should be able to login to phpMyAdmin with **username**: root **passsword**: 'root'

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
  Create your local parameters.yml files based on the dist versions
  ```
  cp config/packages/parameters.yml.dist config/packages/parameters.yml
  cp config/packages/test/parameters.yml.dist config/packages/test/parameters.yml
  echo -e 'APP_ENV=dev\nSECURE_SCHEME="http"' > .env.local
  ```
  Update your local parameters.yml files (in config/packages, config/packages/dev/) with the one you can find [here.](https://confluence.catrob.at/display/CATWEB/Parameters)
  !! Use your database password !!! when updating the parameters.yml file

If you get errors with npm, fix them as it is shown in the console with sudo npm audit fix / sudo npm audit fix --force
 ```
  npm install
  npm install grunt
  php composer.phar install
  php bin/console catrobat:reset --hard
  grunt
  ```

6. **Setup Apache**:
  ```
  sudo ln -s ~/Catroweb-Symfony/public /var/www/catroweb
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

8. Go to the root of the project & and generate the ssh keys and set the **permissions**:
 
  ```
  sh ./docker/app/init-jwt-config.sh
  sh ./docker/app/set-test-permissions.sh
  ```