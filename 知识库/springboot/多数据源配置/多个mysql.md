~~~ xml

<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>dynamic-datasource-spring-boot-starter</artifactId>
    <version>4.2.0</version>
</dependency>

~~~
在DAOImpl 上增加@DS("master") 

~~~ yaml

spring:
  profiles:
    active: dev
======================

spring:
  datasource:
    dynamic:
      primary: master
      strict: false
      datasource:
        master:
          url: jdbc:mysql://localhost:3306/your_master_db
          username: root
          password: root
          driver-class-name: com.mysql.cj.jdbc.Driver
        slave:
          url: jdbc:mysql://localhost:3306/your_slave_db
          username: root
          password: root
          driver-class-name: com.mysql.cj.jdbc.Driver

~~~
