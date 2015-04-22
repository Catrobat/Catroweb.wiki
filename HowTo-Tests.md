  - ```$ php bin/behat```
  - ```$ php bin/phpspec run```

for the behat tests also phantom-js is needed:
  - ```$ phantomjs --webdriver=8643```

If you get errors, try:
  - ```app/console cache:clear --env test```
  - ```chmod 777 -R ./sqlite```

**CAUTION: Will delete your DB content**
  - ```$ php app/console catr:reset``` 


Still problems? To debug, start behat with the pretty-formatter:
  - ```$ php bin/behat -f pretty```

Also, a screenshot is created after every Behat Scenario and the last one is always in ```testreports/screen```