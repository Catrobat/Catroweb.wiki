# Tutorials & Cheat sheets

Here you can find additional Information that might be useful from time to time.

- [Symfony Framework](https://symfony.com/)
  - For a quick start: Symfony  ["Quick Tour"](https://symfony.com/doc/current/quick_tour/the_big_picture.html)
  - Good overview:  [Symfony Best Practice](http://symfony.com/doc/current/best_practices/index.html)
---
- Writing tests with  [Behat](http://behat.org/en/latest/)
  - [CheatSheet](https://confluence.catrob.at/download/attachments/4948000/2012-03-behat-cheat-sheet-en.pdf?version=1&modificationDate=1439212004789&api=v2)
---
- Writing tests with  [phpSpec](http://www.phpspec.net/en/latest)
- ---
-  Writing tests with [phpUnit](https://phpunit.de/)
---
- Working with [Composer](https://getcomposer.org/)
  - [CheatSheet](https://devhints.io/composer)
  - [Packagist](https://packagist.org/) The PHP Package Repository
----
- Working with [Bootstrap 4](https://getbootstrap.com/)
  - [CheatSheet](https://www.creative-tim.com/bootstrap-cheat-sheet)
---
- Working with [SASS](https://sass-lang.com/)
  -  [CheatSheet](https://sass-cheatsheet.brunoscopelliti.com/)
---
---
- Working with [GRUNT](https://gruntjs.com/getting-started)
---

### Clear cache/logs & reset permissions
```
rm -rf var/cache/* 
rm -rf var/log/* 
HTTPDUSER=`ps aux | grep -E '[a]pache|[h]ttpd|[_]www|[w]ww-data|[n]ginx' | grep -v root | head -1 | cut -d\  -f1`
sudo setfacl -R -m u:"$HTTPDUSER":rwX -m u:`whoami`:rwX var/cache var/log 
sudo setfacl -dR -m u:"$HTTPDUSER":rwX -m u:`whoami`:rwX var/cache var/log 
```
---
### Testing Cheat Sheet

Clear the test cache before starting the tests!
```
  bin/console cache:clear -e test
```
|| |
| ---- | ---- |
|google-chrome-stable --headless --remote-debugging-address=0.0.0.0 --remote-debugging-port=9222 | Starts Headless Chrome |
|bin/phpspec run | Start all phpspec tests |
|bin/phpspec run <path> | Start a specific phpspec file |
|bin/phpunit tests | Start all phpUnit tests |
|bin/behat | Start all Behat tests |
|bin/behat -f pretty | Start all Behat Tests with detailed output |
|bin/behat -s XXX | Start a Testing Suite |
|bin/behat scr/.../Features/.../fancyTests.feature | Start all tests in a .feature file |
|bin/behat scr/.../Features/.../fancyTests.feature:63 | Start a specific test in a .feature file |
|bin/console phpcheckstyle | Generates a new php coding style check report |


###  Cheat Sheet

|| |
| ---- | ---- |
| bin/console list | List console commands|
| bin/console catrobat:reset --hard|Recreate database, clear cache |
| chmod o+w public/resources -R|Sometimes neccessary if there are problems with the privileges|
| bin/console doctrine:migrations:XXX | General command for handling migrations XXX can be: status, migrate, diff |
| bin/console fos:user:promote | With parameter --super promotes an user to an admin. <br /> For all options use parameter --help.|
| bin/console fos:user:demote | With parameter --super demotes an user to a "normal" user. <br /> For all options use parameter --help. |
| bin/console fos:user:change-password <username> <password> | Change the users password. <br /> For all options use parameter --help. |
| sudo service apache2 restart| Restart apache|
| bin/console cache:clear | Clear the cache |
| bin/console cache:clear --env=test | Clear the cache for the test environment|
| bin/console about | Useful information about the symfony environment|
