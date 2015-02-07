  - ```$ php bin/behat```
  - ```$ php bin/phpspec run```

for some tests also phantom-js is needed:
  - ```$ phantomjs --webdriver=8643```

If you get errors, try:
**CAUTION: Will delete your DB content**
  - ```$ php app/console catr:reset``` 


Still problems? To debug, start behat with the pretty-formatter:
  - ```$ php bin/behat -f pretty```
