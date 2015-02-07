  - ```$ php bin/behat```
  - ```$ php bin/phpspec run```

for some tests also phantom-js is needed:
  - ```$ phantomjs --webdriver=8643```

If you get errors, try:

  - ```$ php app/console catr:reset``` **CAUTION: Will delete your DB content**
  - ```$ php app/console cache:clear --env=test```
  - delete the .sqlite files in /sql
  - ```$ php app/console catrobat:test:generate```

