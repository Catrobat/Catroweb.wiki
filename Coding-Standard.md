# Catroweb Coding Standard

### PHP
- For Php we use this  Coding Standard ([click here](https://confluence.catrob.at/display/CATWEB/Coding+Standard)).

- This standard can be tested with **PHPCheckStyle**:
 (more info in the _HowTo testing_ section)
  ```
      bin/console phpcheckstyle
  ```

---
### Javascript

---
### SASS / CSS
- use the **hyphens naming convention** for **classes** and **id**s 
_Example:_
  ```
  <div  class="default-wrapper"  id="program-wrapper-of-death"></div>
  ```
- **avoid names** that could be **used in libraries** 
-  **css selectors** should be more **specific** than just .base 
_Selector Example:_
  ```
  div#wrapper .container > .program
  {
    background-color: red;
  }
  ```

### Additional information:
- All scss/js files have to be in the assets folder. Do not create/move them directly to the public folder.
This should be done via grunt. 