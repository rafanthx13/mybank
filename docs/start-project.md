# Como iniciei o projeto

+ 01 - No spring starter: https://start.spring.io/
  + Projeto:Maven, Java, Spring 4.0.6; Packaing: JAR
    + Dependenciais:
      + Lombok
      + Spring Boot Dev Tools
      + Spring Web
      + Spring Data JPA
      + PostgreSQL Driver
      + Validation
      + Flyway Migration
      + Spring Security
+ 02 - Configurar banco de dados postgreSQL
````properties
spring.application.name=mybank

server.port=8080

# DATABASE
spring.datasource.url=jdbc:postgresql://localhost:5432/bank
spring.datasource.username=bankuser
spring.datasource.password=bankpass

# JPA
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
````
+ 03 - Banco de dados postgreSQL no docker composer no docker desktop (Windows)