  - ```$ php composer.phar install```
  - ```$ php app/console doctrine:schema:create```

If you want to fill your database with dummy projects:

  - ```$ php app/console doctrine:fixtures:load```

If you have problems with chache/log permissions, use:

  - ```$ HTTPDUSER=`ps aux | grep -E '[a]pache|[h]ttpd|[_]www|[w]ww-data|[n]ginx' | grep -v root | head -1 | cut -d\  -f1` ```
  - ```$ sudo setfacl -Rn -m u:"$HTTPDUSER":rwX -m u:`whoami`:rwX app/cache app/logs```
  - ```$ sudo setfacl -dRn -m u:"$HTTPDUSER":rwX -m u:`whoami`:rwX app/cache app/logs```