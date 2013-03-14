## How to change data base with out source files

In webclient-{...}*.war* file you can find `webclient.properties` properties file. (`WEB-INF/classes/webclient.properties`) In which data base properties can be found:

     jdbc.driver=com.mysql.jdbc.Driver
     jdbc.url=jdbc:mysql://172.18.128.148:3306/jaggerdb
     jdbc.user=jagger
     jdbc.password=rocks

So before deploying webclient on tomcat (or any where else) you can edit this file, and set properties you need.

it works, but is it ok? 
    


