Currently development of this apps for OC are staled and only support for bugfixes and users contribution, if some has interest in the proyect please post in issues!

The setup here are **only Linux and Mac** !

# Tools Setup
* Install Java
* Install NPM & tools
  * [NodeJS Installation](https://nodejs.org)
  * Grunt and Bower
```
sudo npm install -g grunt-cli
sudo npm install -g bower
```

* Install [Docker] (https://docs.docker.com/installation)
* Install [Maven 3.0.5](http://archive.apache.org/dist/maven/maven-3/3.0.5/binaries/)
* Install [ZendStudio](http://www.zend.com/de/products/studio) 

# Environment Setup
* Just clone the repo
* Setup docker for [port forwarding and remote API] (http://kekz-box.de/wiki/index.php/Docker)
* To run all unit tests execute
```mvn clean test```

* To run only javascript test go to one module and execute

```grunt test```

* For javascript unit test debugging execute:

```karma start src/test/webapp/karma.conf.js```
 
and point your browser to http://localhost:9080/

# Docker Setup

* For running the all tests within a docker container:
```
mvn30 clean verify -Denv.BUILD_NUMBER=42 -Doc_version=OC80 -Drc_version=RC11 -Ddb_type=mysql  -Dwebdriver.base.url=http://127.0.0.1:49080/owncloud/
```
You can use different Roundcube version (RC07,RC08,RC09,RC10,RC11) and OwnCloud Versions (OC60,OC70,OC80) as parameter. After passing them via the above maven command you're container exposed the OwnCloud Installation via http://127.0.0.1:49080/owncloud/ and Roundcube at http://127.0.0.1:49080/roundcube/.

The Logins are the following:
* Roundcube:
  * positive@roundcube.owncloud.org / 42
  * positive2@roundcube.owncloud.org / 43
* OwnCloud:
  * positive@roundcube.owncloud.org / 42
  * admin / password

There is also phpmyadmin available at http://127.0.0.1:49080/phpmyadmin/index
  * oc_testing / password