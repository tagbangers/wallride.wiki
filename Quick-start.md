Running WallRide
-----------------

### Prerequisites
* git
* Java8 or better
* maven
* mysql

### Step1: Check out the sources

    git clone git://github.com/tagbangers/wallride.git
    cd wallride

### Step2: Edit application properties

    mkdir <WALLRIDE_HOME>
    mkdir <WALLRIDE_HOME>/config
    cp wallride-core/src/main/resources/application.properties <WALLRIDE_HOME>/config

Edit \<WALLRIDE_HOME\>/config/application.properties. 
Required properties are:
*     spring.datasource.url
*     spring.datasource.username
*     spring.datasource.password
*     spring.mail.host
*     spring.mail.port

### Step3: Run the setup wizard

    cd wallride-bootstrap
    mvn spring-boot:run -P jar -Drun.jvmArguments=-Dwallride.home=file:<WALLRIDE_HOME>/

Please don't forget to write **file:** before the argument of wallride.home.

Point your browser to  
http://localhost:8080/_admin/setup