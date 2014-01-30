Building WallRide
-----------------

### Prerequisites
* git
* Java7 or better
* maven

### Step1: Check out the sources

    git clone git://github.com/tagbangers/wallride.git
    cd wallride

### Step2: Build

    mvn package

war file is generated in the `target` folder.

---------------------------------------

Running WallRide 
----------------

### Prerequisites
* Java7 or better
* Tomcat7 or better
* MySQL5 or better

### Step1: Configure WallRide's context in Tomcat

    <Context path="/wallride" docBase="path/to/wallride.war" debug="0" useHttpOnly="true">
      <env-entry>
        <env-entry-name>JDBC_CONNECTION_STRING</env-entry-name>
        <env-entry-value>[YOUR MySQL CONNECTION URI]</env-entry-value>
        <env-entry-type>java.lang.String</env-entry-type>
      </env-entry>
      <env-entry>
        <env-entry-name>JDBC_USERNAME</env-entry-name>
        <env-entry-value>[YOUR MySQL USERNAME]</env-entry-value>
        <env-entry-type>java.lang.String</env-entry-type>
      </env-entry>
      <env-entry>
        <env-entry-name>JDBC_PASSWORD</env-entry-name>
        <env-entry-value>[YOUR MySQL PASSWORD]</env-entry-value>
        <env-entry-type>java.lang.String</env-entry-type>
      </env-entry>
      <env-entry>
        <env-entry-name>AWS_ACCESS_KEY_ID</env-entry-name>
        <env-entry-value>[YOUR AWS ACCESS KEY]</env-entry-value>
        <env-entry-type>java.lang.String</env-entry-type>
      </env-entry>
      <env-entry>
        <env-entry-name>AWS_SECRET_KEY</env-entry-name>
        <env-entry-value>[YOUR AWS SECRET KEY]</env-entry-value>
        <env-entry-type>java.lang.String</env-entry-type>
      </env-entry>
      <env-entry>
        <env-entry-name>JGROUPS_S3_BUCKET</env-entry-name>
        <env-entry-value>[YOUR S3 BUCKET NAME]</env-entry-value>
        <env-entry-type>java.lang.String</env-entry-type>
      </env-entry>
    </Context>

AWS User specified by `AWS_ACCESS_KEY_ID` is required to have access to the S3 bucket specified in `JGROUPS_S3_BUCKET` and the S3 buket to store media files.  
You can configure the save path to the media file by setup screen of WallRide.

These details can also be configured in conf/Catalina/localhost/wallride.xml

### Step2: Fix memory and environment settings in Tomcat

Edit Tomcat's bin/setenv.sh file (or create this file if it does not exist) and add the following to this file:

    export CATALINA_OPTS="$CATALINA_OPTS -Dspring.profiles.active=product -Xms128m -Xmx512m -XX:MaxPermSize=256m"

### Step3: Deploying the war file

Place the war file under the webapp, Start Tomcat.

### Step4: Run the setup wizard

Point your browser to  
http://localhost:8080/wallride/_admin/setup