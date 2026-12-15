# Capgemini Java Full-Stack Training

This repo collects the work I did during the **Capgemini Full Stack Development in Java** training (C2TC programme), from C fundamentals through Core Java, Spring Core, Spring Boot REST APIs and Angular front ends.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)

> This repo brings together what used to be separate repos. Each project keeps its full commit history.

## Contents

| # | Module | Project | What it covers |
|---|---|---|---|
| 01 | C programming | [`assignments`](01-c-programming/assignments) | Structs, arrays and functions: a student records and marks program |
| 02 | Core Java | [`java-programs`](02-core-java/java-programs) | Day-by-day exercises and assignments: OOP, abstraction, interfaces, polymorphism, collections, exceptions and JDBC |
| 02 | Core Java | [`shopping-mall`](02-core-java/shopping-mall) | Entity modelling for a shopping mall (customers, malls) |
| 02 | Core Java | [`mall-team-project`](02-core-java/mall-team-project) | Git team-collaboration exercise (Mall module) |
| 03 | Spring Core | [`springcore-examples`](03-spring-core/springcore-examples) | Dependency injection and XML bean configuration (`applicationcontext.xml`) |
| 04 | Spring Boot | [`user-service`](04-spring-boot/user-service) | User CRUD REST API with Spring Data JPA and PostgreSQL (Gradle) |
| 04 | Spring Boot | [`course-management`](04-spring-boot/course-management) | Course management REST API with a layered controller → service → repository design and MySQL |
| 04 | Spring Boot | [`data-report-processing`](04-spring-boot/data-report-processing) | Customer and order APIs with data processing and report services |
| 04 | Spring Boot | [`jpa-mapping`](04-spring-boot/jpa-mapping) | JPA entity relationships (one-to-many) with Spring Data |
| 05 | Angular | [`user_app`](05-angular/user_app) | Angular front end for the Spring Boot `user-service` API |
| 05 | Angular | [`angular_forms`](05-angular/angular_forms), [`testing_forms`](05-angular/testing_forms) | Template-driven and reactive forms |
| 05 | Angular | [`bindingapp`](05-angular/bindingapp), [`interaction_app`](05-angular/interaction_app) | Data binding and component interaction (`@Input`/`@Output`) |
| 05 | Angular | [`directive_app`](05-angular/directive_app), [`pipe_app`](05-angular/pipe_app) | Built-in and custom directives and pipes |
| 05 | Angular | [`service_app`](05-angular/service_app), [`employee_det`](05-angular/employee_det) | Services and dependency injection |
| 05 | Angular | [`code_cafe_app`](05-angular/code_cafe_app), [`webapp`](05-angular/webapp), [`sample_App`](05-angular/sample_App) | Multi-component apps and routing |

## Running the projects

**Spring Boot (Maven):**

```bash
cd 04-spring-boot/course-management
export DB_PASSWORD=your_mysql_password   # database credentials come from environment variables, never from committed files
./mvnw spring-boot:run
```

**Spring Boot (Gradle):** `cd 04-spring-boot/user-service && ./gradlew bootRun`

**Angular:**

```bash
cd 05-angular/user_app
npm install
npx ng serve
```

**C:** `gcc 01-c-programming/assignments/Assignment1.c -o assignment1 && ./assignment1`

## Author

**Sathiyasri U**: [GitHub](https://github.com/sathiyasri-s) · [LinkedIn](https://www.linkedin.com/in/sathiyasri-u/) · [Portfolio](https://sathiyasri-s.github.io)
