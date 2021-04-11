# Setup Guide Ubuntu

1. Download and install **Ubuntu** from [here.](http://www.ubuntu.com/) You need Ubuntu 18.04.1 or higher to install MariaDb from apt in order for this step to work smoothly!

_Optional you might want to update your OS version first:_
_If you have already a 18.04.0 ubuntu lts system you have to upgrade to the current version 18.04.3:_
  ```
sudo apt update
sudo apt upgrade
sudo do-release-upgrade
  ```
_(if this command fails, you have to open the file /etc/update-manager/release-upgrades with sudo rights and change promt=lts to promt=normal)_
_Follow the installation guide (several times pressing y)_

2. **Install Prerequisites**: 
  ```
sudo apt install php7.4-common php7.4-cli php7.4-curl php7.4-intl php-apcu php-imagick php-mbstring gettext git curl php-xdebug
sudo apt install apache2
sudo apt install python2
sudo apt install ruby
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
echo "eval \$($(brew --prefix)/bin/brew shellenv)" >>~/.profile
eval $(/home/linuxbrew/.linuxbrew/bin/brew shellenv)
brew install gcc
brew install grunt

  ```


3. **Install MariaDB and phpMyAdmin**:

```
sudo apt install mariadb-server
sudo mysql_secure_installation
sudo apt install mariadb-client
```

Install phpmyadmin
- db/phpmyadmin settings + db creation:  
   - choose apache2  (**check it with 'space'** (if there is no * it is  **NOT** checked!,))  
   - choose dbconfig yes
```
sudo apt install phpmyadmin
```

If phpmyadmin has errors, just run:
```
sudo sed -i "s/|\s*\((count(\$analyzed_sql_results\['select_expr'\]\)/| (\1)/g" /usr/share/phpmyadmin/libraries/sql.lib.php
```

Installing  sass 
```
npm install -g sass
```
If you get permission errors run the following command and try again
```
sudo chown -R $(whoami) /usr/local
```

3. Configure and **set up MariaDb and Phpmyadmin**: 
 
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

4. Install **elasticsearch** (Foselastica is currently only supporting version < 7):
```
sudo apt install openjdk-8-jre-headless

wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.8.13.deb
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.8.13.deb.sha512
shasum -a 512 -c elasticsearch-6.8.13.deb.sha512 
sudo dpkg -i elasticsearch-6.8.13.deb
sudo systemctl start elasticsearch.service
```
Check if it works with: 
```
curl -X GET "localhost:9200/?pretty"
```
And for autostart on your system:
```
sudo /bin/systemctl daemon-reload
sudo /bin/systemctl enable elasticsearch.service
```

5. **Setup git** name and email:
  ```
  git config --global user.name "user_name"
  git config --global user.email "email_id"
  ```

6. Go to https://github.com/Catrobat/Catroweb and **fork** the repository


7. **Setup Catroweb**:
  ```
  git clone <your-forked-repo>
  cd Catroweb
  git remote add catroweb https://github.com/Catrobat/Catroweb.git
  git checkout develop
  git pull catroweb develop
  php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
  php -r "if (hash_file('sha384', 'composer-setup.php') === '756890a4488ce9024fc62c56153228907f1545c228516cbf63f885e036d37e9a59d27d63f46af1d4d07ee0f76181c7d3') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
  php composer-setup.php --install-dir /usr/bin --filename composer
  php -r "unlink('composer-setup.php');"
  ``` 
The hash used for the composer setup is for the version: v2.0.12. As new version gets added, the hash will be changed. So you can get the latest version codes from [here](https://getcomposer.org/download/)

If you get errors with npm, fix them as it is shown in the console with sudo npm audit fix / sudo npm audit fix --force
 ```
  npm install
  npm install grunt
  composer install
  php bin/console catrobat:reset --hard
  grunt
  ```

8. **Setup Apache** :
  ```
  sudo ln -s PATH/TO/YOUR/PUBLIC/FOLDER /var/www/catroweb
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
  
9.  Install **Google Chrome** for testing
```
sudo apt install gdebi-core wget
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo gdebi google-chrome-stable_current_amd64.deb
```

10. Go to the root of the project & and generate the ssh keys and set the **permissions**:
 
  ```
  sh ./docker/app/init-jwt-config.sh
  sh ./docker/app/set-permissions.sh
  ```