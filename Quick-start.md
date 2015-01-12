Building WallRide
-----------------

### Prerequisites
* git
* Java7 or better
* maven

### Step1: Check out the sources

    git clone git://github.com/tagbangers/wallride.git
    cd wallride

### Step2: Edit config file

    mkdir [WALLRIDE_HOME]
    mkdir [WALLRIDE_HOME]/config
    cd config
    Copy and edit application.properties

### Step3: Build

    mvn spring-boot:run -P jar -Drun.jvmArguments=-Dwallride.home=[WALLRIDE_HOME]

war file is generated in the `target` folder.

---------------------------------------

Running WallRide 
----------------

### Prerequisites
* Java7 or better
* Tomcat7 or better
* MySQL5 or better

### Step1: Configure WallRide's context in Tomcat

    <Context path="/wallride" useHttpOnly="true">
      <Parameter name="SYSTEM.JDBC_CONNECTION_STRING" value="[YOUR MySQL CONNECTION URI]" />
      <Parameter name="SYSTEM.AWS_ACCESS_KEY_ID" value="[YOUR AWS ACCESS KEY]" />
      <Parameter name="SYSTEM.AWS_SECRET_KEY" value="[YOUR AWS SECRET KEY]" />
      <Parameter name="SYSTEM.SMTP_HOST" value="[YOUR SMTP HOST]" />
      <Parameter name="SYSTEM.SMTP_FROM" value="[YOUR SMTP FROM ADDRESS]" />
      <Parameter name="SYSTEM.JGROUPS_CONFIGURATION_FILE" value="jgroups-ec2.xml" />
      <Parameter name="SYSTEM.JGROUPS_S3_BUCKET" value="[YOUR S3 BUCKET NAME]" />
      <Parameter name="SYSTEM.SECURITY_ADMIN_FORCE_SSL" value="[true or false]" />
    </Context>

AWS User specified by `AWS_ACCESS_KEY_ID` is required to have access to the S3 bucket specified in `JGROUPS_S3_BUCKET` and the S3 buket to store media files.  
You can configure the save path to the media file by setup screen of WallRide.

These details can also be configured in conf/Catalina/localhost/wallride.xml

### Step2: Fix memory in Tomcat

Edit Tomcat's bin/setenv.sh file (or create this file if it does not exist) and add the following to this file:

    export CATALINA_OPTS="$CATALINA_OPTS -Xms128m -Xmx512m -XX:MaxPermSize=256m"

### Step3: Deploying the war file

Place the war file under the webapp, Start Tomcat.

### Step4: Run the setup wizard

Point your browser to  
http://localhost:8080/wallride/_admin/setup