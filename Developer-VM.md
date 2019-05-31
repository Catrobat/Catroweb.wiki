# Developer VM

If you like to work with an Virtual Machine, there is already one set up. (Ubuntu 18.04)
You can get it [here.](https://1drv.ms/u/s!AuZE9YACHBqevUGpfxfLhGV0ta2r "https://1drv.ms/u/s!AuZE9YACHBqevUGpfxfLhGV0ta2r")

### First things  to do in the VM

1. **Setup git** name and email:
  ```
  git config --global user.name "user_name"
  git config --global user.email "email_id"
  ```
2. **Update the vm**: 
  ```
  sudo apt-get update
  sudo apt-get upgrade
  ```
3. **Fork the [catroweb repository](https://github.com/Catrobat/Catroweb-Symfony)**
4. **Clone your forked repository**
5. **Set the project permissions**
6. **Update the project**:
  ```
  git pull
  php composer.phar install
  php bin/console catrobat:reset --hard
  grunt
  ```
7. Optional but recommended:
Register phpStorm. <br />
Students get a free license.More information at: https://www.jetbrains.com/student/

That's it. You can start testing.