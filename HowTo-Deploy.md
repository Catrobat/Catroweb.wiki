# Capifony
We are using capifony to deploy to our development- and production-Server. To use capifony, please first run
`gem install capifony`

_Note: For `gem` you have to run `sudo apt-get install rubygems`_

Next you have to modify the file app/config/deploy.rb. Ask our coordinator for the settings of server etc.

To deploy to the server, go into the root directory and run

`cap deploy`

Everything else should happen magically.