# Configure Elasticsearch on Ubuntu 18.04

***

### Prerequisites
You should have openJDK 11 installed on your machine.

***

### Installing Elasticsearch
1. Add the public GPG key to APT
 ``` 
  curl -fsSL https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
 ``` 

2. Elasticsearch 6 will be installed, since [FOSElasticaBundle](https://github.com/FriendsOfSymfony/FOSElasticaBundle) supports currently Elasticsearch 6.
 ``` 
  echo "deb https://artifacts.elastic.co/packages/6.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-6.x.list
 ``` 
3. Install Elasticsearch
 ``` 
  sudo apt update && sudo apt install elasticsearch
 ``` 
4. Run `sudo nano /etc/elasticsearch/elasticsearch.yml` and Replace `#network.host` with `network.host: localhost`. 
5. Start Elasticsearch with `sudo systemctl start elasticsearch`, for auto start every time `sudo systemctl enable elasticsearch` .
6. Run `curl -X GET 'http://localhost:9200'` for checking the connection with Elasticsearch.

***

### FOSElasticaBundle
  - Run `php bin/console fos:elastica:populate` for creating indexes and `php bin/console fos:elastica:reset` for resetting indexes.


***


For questions contact **jack.shahhoud@gmail.com**