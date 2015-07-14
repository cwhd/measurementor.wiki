 ### Environment setup
+ Install [Java](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html): Note that Java 7 also works for this project.
+ Install [NodeJS](https://nodejs.org/) (at least version 0.12.4).
+ Install **npm** for all users using the following command:
    >sudo npm install -g
+ Install **grunt** using the following command:
    >npm install -g grunt-cli

### Additional Stuff
+ Install [Elastic](https://www.elastic.co/) : used for indexing data for searching - Optional. 

  You will have 2 options for elasticsearch environments:
 	- the default spring profile is using an embedded instance (elastic search files will be stored under /data)
 	- you can create other profiles and configure external instances.
+ Other tools worth looking into
	- [Kibana](http://www.elasticsearch.org/guide/en/kibana/current/) : used for displaying pretty dashboards.
	- [Groovy](http://groovy.codehaus.org/) : because Groovy is fun!
