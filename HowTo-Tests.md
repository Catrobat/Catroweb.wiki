  - ```$ php bin/behat -p=api```
  - ```$ php bin/phpspec run```

If you get errors, try:
  - ```$ php app/console cache:clear --env=testsqlite```
  - ```$ php app/console cache:clear --env=test```
  - delete the .sqlite files in /sql
  - ```$ php app/console catrobat:test:generate```

