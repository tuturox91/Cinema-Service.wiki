1. [Main setup](#Main-setup)
2. [Change application poperties](#Change-application-poperties)
3. [Automated Data Initialization](#Automated-Data-Initialization)
4. [Endpoints](#Endpoints)

***

# Main setup
1. At start, you need to fork this repository.
2. To run this project, you need to make sure you have the following components installed:
   * Some kind of IDE e.g. IntelliJ IDEA Ultimate ([download here](https://www.jetbrains.com/idea/download/#section=windows))
   * JDK 17 ([installation guide](https://docs.oracle.com/en/java/javase/17/install/overview-jdk-installation.html#GUID-8677A77F-231A-40F7-98B9-1FD0B48C346A))
   * Apache Maven ([download here](https://maven.apache.org/download.cgi), [installation guide](https://maven.apache.org/install.html))
   * MySql ([installation guide](https://dev.mysql.com/doc/mysql-installation-excerpt/8.0/en/))
   * Tomcat 9 ([installation guide](https://medium.com/@ngotantien/how-to-install-apache-tomcat-9-on-windows-mac-os-x-ubuntu-and-get-started-with-java-servlet-45f959d7ee0a))

3. Use [MySql Workbench](https://dev.mysql.com/downloads/workbench/) for create a [new conntection](https://dev.mysql.com/doc/workbench/en/wb-getting-started-tutorial-create-connection.html).
4. Create new Schema (database).
    * In **Default Charset** drop-down list use **UTF-8**.
    * In **Default Collation** drop-down list use **utf8_general_ci**.

*You don't need to create tables manually. Hibernate will do everything for you.*
***
## Change application poperties

Setup connection and driver in file:   *src -> main -> resources -> application.properties*

```
db.driver= YOURE DRIVER
db.url= YOURE DB URL
db.user=YOURE USER LOGIN
db.password= YOURE USER PASSWORD
```
 

***
## Automated Data Initialization

In utils package you can find DataInitializer class. His automaticly add first User and Admin to DB:

You can login used this info:

Admin:
* login: admin@mail.com
* password: admin1234

User:
* login: user@mail.com
* password: user1234

***
## Endpoints

For work with endpoints better to use [Postman](https://www.postman.com/downloads/).

*List of available end-points:*

* POST: /register - all
* GET: /cinema-halls - user/admin
* GET: /movie-sessions/available - user/admin
* GET: /movies - user/admin
* POST: /cinema-halls - admin
* POST: /movies - admin
* POST: /movie-sessions - admin
* PUT: /movie-sessions/{id} - admin
* DELETE: /movie-sessions/{id} - admin
* GET: /users/by-email - admin
* GET: /orders - user
* POST: /orders/complete - user
* PUT: /shopping-carts/movie-sessions - user
* GET: /shopping-carts/by-user - user

