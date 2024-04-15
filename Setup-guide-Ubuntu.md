# Setup Guide Ubuntu

### 1. Setup operating system

Download and install **Ubuntu** from [here.](http://www.ubuntu.com/) You need Ubuntu 18.04.1 or higher to install MariaDB from apt in order for this step to work smoothly! Also tested with Ubuntu 20.

If you are already using an old Ubuntu version, here is a quick how-to upgrade:
  ```
sudo apt update
sudo apt upgrade
sudo do-release-upgrade
  ```
_(if this command fails, you have to open the file /etc/update-manager/release-upgrades with Sudo rights and change promt=lts to promt=normal)_
_Follow the installation guide (several times pressing y)_

### 2. Install prerequisites: 
  ```
sudo apt install curl
sudo apt install php8.3-common php8.3-ldap php8.3-cli php8.3-curl php8.3-intl php8.3-apcu php8.3-imagick php8.3-mbstring php8.3-xml php8.3-fpm php8.3-mysql php8.3-gd php8.3-zip
sudo apt install apache2
sudo apt install npm
  ```

#### Install and Setup Git
```
sudo apt install git
git config --global user.name "user_name"
git config --global user.email "email_id"
```

#### Install Composer
```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === '906a84df04cea2aa72f40b5f787e49f22d4c2f19492ac310e8cba5b96ac8b64115ac402c8cd292b8a03482574915d1a8') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"
``` 
The hash used for the composer setup is for the version: v2.0.12. As new version gets added, the hash will be changed. So you can get the latest version codes from [here](https://getcomposer.org/download/)

### 3. Install MariaDB and phpMyAdmin:

```
sudo apt install mariadb-server
```
```
sudo mysql_secure_installation
```
```
sudo apt install mariadb-client
```

#### Install phpmyadmin 
The installation process requires your input - choose the following:
   - choose apache2  (**check it with 'space'** (if there is no * it is  **NOT** checked!,))  
   - choose dbconfig yes
```
sudo apt install phpmyadmin
```

If phpmyadmin has errors, just run:
```
sudo sed -i "s/|\s*\((count(\$analyzed_sql_results\['select_expr'\]\)/| (\1)/g" /usr/share/phpmyadmin/libraries/sql.lib.php
```

#### Configure and **set up MariaDb**: 
 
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

### 4. Install **elasticsearch**
https://ourcodeworld.com/articles/read/1508/how-to-install-elasticsearch-7-in-ubuntu-2004
```
curl -fsSL https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list
sudo apt update
sudo apt install elasticsearch
sudo systemctl start elasticsearch
sudo systemctl enable elasticsearch
```
Check if it works with: 
```
curl -X GET "localhost:9200/?pretty"
```


### 5. Go to https://github.com/Catrobat/Catroweb and **fork** the repository


### 6. Setup Catroweb:
```
  git clone <your-forked-repo>
  cd Catroweb
  git remote add catroweb https://github.com/Catrobat/Catroweb.git
  git checkout develop
  git pull catroweb develop
```

 ```
  npm install
  php composer.phar install
  php bin/console catrobat:reset --hard
  npm run dev
  ```

If you get errors with npm, fix them as it is shown in the console with sudo npm audit fix / sudo npm audit fix --force

If composer.phar is missing, move the composer file into your directory ;)


### 8. Setup Apache :
  ```
  sudo ln -s PATH/TO/YOUR/CATROWEB_PUBLIC/FOLDER /var/www/catroweb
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
  
### 9.  Install **Google Chrome** for testing
```
sudo apt install gdebi-core wget
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo gdebi google-chrome-stable_current_amd64.deb
```

### 10. Go to the root of the project & and generate the ssh keys and set the **permissions**:
 
  ```
  sh ./docker/app/init-jwt-config.sh
  sh ./docker/app/set-permissions.sh
  ```