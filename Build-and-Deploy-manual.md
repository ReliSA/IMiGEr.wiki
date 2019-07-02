# Build
!! Before you can start you need to have on your PC:
* `Java 1.8` or higher
* `Maven`
* `NPM`
* `Tomcat` (tested on version 8.5)
* `MySql server`


## Download JS libs:
**From commit [25902a9](https://github.com/ReliSA/IMiGEr/commit/25902a920d95e0154e84657080e500e1fa19bae5) is done automatically with `maven install`**

`cd sources/imiger-core/src/main/webapp`

`npm install`

## Build
`cd sources`

`mvn clean install`

This sequence creates `war` file `sources/imiger-core/target/imiger.war` which can be deployed directly to Tomcat

# Database
Schema with name `visualization_tool` is required to be in your database

Before run you need to create tables in `visualization_tool` schema in database with script: `sources/imiger-core/create_table.sql`

Default parameters can be changed in file: `sources/imiger-core/src/main/resources/mybatis-config.xml` where are parameters:
* driver
* creadentials
* database url


# Get started in IntelliJ IDEA
This manual was written for IntelliJ IDEA 2018.3.3 (Ultimate Edition).

1. Open `sources` directory in IntelliJ
2. Build configuration:

   a. Open `Run -> Edit Configurations`

   b. Add new configuration: `+ button -> Tomcat Server -> Local`

   c. On Server tab `Configue` Application Server
   ![IntelliJ application server configuration](https://github.com/ReliSA/IMiGEr/blob/master/documents/wiki%20data/application_server_config.png)

   d. On Server tab `Open browser -> URL -> http://localhost:8080/imiger`

   e. On Server tab `Before launch` remove Build Goal

   f. On Server tab `Before launch -> + button -> Run maven goal -> Command Line -> Install` 
   
   g. On Deployment tab `+ button -> External Source -> Path to imiger.war`

   h. On Deployment tab `Application context` = `/imiger`
   
**!!! In IntelliJ IDEA Community Edition is helpful Smart Tomcat plugin**.

