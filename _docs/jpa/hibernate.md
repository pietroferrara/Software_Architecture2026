---
title: 1. JPA (Hibernate)
category: 08. JPA (Hibernate)
order: 1
exclude: false
excluded_in_search: false
---
![Hibernate logo]({{ site.baseurl }}/images/hibernate_logo.png)
<h2>Contents</h2>
* toc
{:toc}

## Introduction
We have our multi-container application, with a MySQL database running in its own container. We now want to connect our REST service to the database, so that our students survive a restart of the application.  
In the previous lesson, we mentioned JPA and Hibernate. Let's delve into them.

## JPA and ORM
JPA (Jakarta Persistence API, formerly Java Persistence API) is an API specification that defines standard techniques and guidelines for Object Relational Mapping (ORM) and database operations.  
ORM is a programming technique that maps the entities of an application (for example, Java objects) to the entries of a relational database (the rows of a table). In this way, we work with objects, and the ORM tool translates our operations into SQL queries.  
We want to stress the fact that JPA is not an implementation: it is only a set of interfaces and annotations (in the `jakarta.persistence` package). The implementation is provided by the ORM tools that adhere to the JPA specification.

## Hibernate
<a target="_blank" rel="noopener noreferrer" href="https://hibernate.org/orm/">Hibernate</a> is the most widely used implementation of JPA, and it is the default one in Spring Boot. Since our code uses only the JPA interfaces and annotations, we could switch to another implementation (e.g., EclipseLink) without touching our code.  
On top of JPA, we use <a target="_blank" rel="noopener noreferrer" href="https://spring.io/projects/spring-data-jpa">Spring Data JPA</a>, a Spring project that writes for us the code to access the database: as we will see, we only have to declare an interface, and Spring implements it.

### Project dependencies
To work with JPA and Hibernate, we need to add some dependencies to our StudentsApp. Edit the build.gradle.kts file of the project and add the Spring Data JPA starter (that includes Hibernate), its test starter, and the MySQL driver:
{% highlight kotlin %}
dependencies {
    implementation(platform("org.apache.camel.springboot:camel-spring-boot-bom:4.23.0"))
    implementation("org.apache.camel.springboot:camel-spring-boot-starter")
    implementation("org.apache.camel.springboot:camel-ftp-starter")
    implementation("org.apache.camel.springboot:camel-jackson-starter")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    implementation("org.springframework.boot:spring-boot-starter-hateoas")
    implementation("org.springframework.boot:spring-boot-starter-webmvc")
    developmentOnly("org.springframework.boot:spring-boot-devtools")
    runtimeOnly("com.mysql:mysql-connector-j")
    testImplementation("org.springframework.boot:spring-boot-starter-data-jpa-test")
    testImplementation("org.springframework.boot:spring-boot-starter-hateoas-test")
    testImplementation("org.springframework.boot:spring-boot-starter-webmvc-test")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}
{% endhighlight %}
Note that we don't specify the versions: the Spring Boot plugin chooses versions of Hibernate and of the MySQL driver that work with our version of Spring.  
Why do we need a MySQL driver? Hibernate can work with many DBMSs (e.g., MySQL, PostgreSQL, Oracle, ...), and every DBMS has its own driver (a JDBC driver, in Java), which knows how to communicate with a specific DBMS server. It is `runtimeOnly` because our code never uses it directly: only Hibernate does, at runtime.

## Application Properties
Then, we tell Spring how to connect to the database. Add these properties to application.properties:
{% highlight bash %}
spring.datasource.url=jdbc:mysql://localhost:3306/studentsapp?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=secret_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.open-in-view=false
{% endhighlight %}
- `spring.datasource.url` is the JDBC URL of our database: the MySQL server is on localhost (port 3306), and the database is named studentsapp. With `createDatabaseIfNotExist=true`, the driver creates the database the first time we connect. Note that this URL works when we launch the application from our machine (e.g., from the IDE): we will see in a moment how to change it when the application runs inside Compose.
- `spring.datasource.username` and `spring.datasource.password` are the credentials: we use root and the password that we set in `MYSQL_ROOT_PASSWORD` in compose.yaml. (In a real application, we would create a dedicated user with fewer permissions, and we would not write the password in a file stored with our code.)
- `spring.jpa.hibernate.ddl-auto=update` tells Hibernate to create (or update) the tables of the database starting from our classes. Other values are `create` (drops and recreates the tables at every start: all the data are lost!), `validate` (only checks that the tables match our classes), and `none`. `update` is very handy during development, but in production databases are usually changed with migration tools (e.g., <a target="_blank" rel="noopener noreferrer" href="https://documentation.red-gate.com/flyway">Flyway</a>).
- `spring.jpa.show-sql=true` prints in the logs the SQL queries generated by Hibernate: it is useful to understand what's going on.
- `spring.jpa.open-in-view=false` disables a Spring feature that keeps the connection to the database open until the HTTP response is written. We don't need it, and Spring logs a warning if we don't set it explicitly.

Note that we don't need to specify the driver class, nor the *dialect* (the "flavor" of SQL that Hibernate generates for a specific DBMS): Spring detects the driver from the URL, and Hibernate detects the dialect when it connects to the database.

## Models
JPA provides some annotations that map Java classes (and their attributes) to database tables (and their columns). Let's add them to our Student model:
{% highlight java %}
package com.example.studentsapp.models;

import com.fasterxml.jackson.annotation.JsonIgnore;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import org.springframework.hateoas.RepresentationModel;

@Entity
@Table(name = "students")
public class Student extends RepresentationModel<Student> {
    @Id
    private String id;
    private String name;
    private String surname;
    @JsonIgnore
    private boolean exported = false;

    protected Student() {
        // required by JPA
    }

    public Student(String name, String surname, String id) {
        this.name = name;
        this.surname = surname;
        this.id = id;
    }

    // getters, setters and toString: unchanged
}
{% endhighlight %}
- `@Entity` says that this class must be treated as an entity, i.e., its objects are stored in the database.
- `@Table(name = "students")` says which table stores the entity (by default, the name of the class).
- `@Id` marks the primary key of the table: in our case, the id of the student.
- All the other attributes are mapped to columns with the same name (`name`, `surname`, and `exported`). If you want to customize a column, you can use the `@Column` annotation: for example, `@Column(name = "last_name", nullable = false)`.
- JPA requires a constructor without parameters: when Hibernate reads a student from the database, it creates the object with this constructor, and then it sets the attributes. It can be `protected`, so we don't use it by mistake.

Did you notice what we removed? The constructor no longer adds the self link. As we just said, Hibernate does not call our constructor, so the students read from the database would have no links. Moreover, links are a concern of our REST API, not of the database: we will add them in the controller.

## Repository
In the Spring lessons, our `StudentRepository` stored the students in a `HashMap`. Now, we replace the whole class with this interface:
{% highlight java %}
package com.example.studentsapp.repositories;

import com.example.studentsapp.models.Student;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;

public interface StudentRepository extends JpaRepository<Student, String> {
    List<Student> findByNameIgnoreCase(String name);

    List<Student> findByExportedFalse();
}
{% endhighlight %}
That's all! We don't need to implement this interface: Spring Data JPA does it for us, when the application starts. `JpaRepository<Student, String>` (a repository of `Student`s, whose id is a `String`) already provides the most common operations, for example:
- `findAll()`: returns all the students (`SELECT * FROM students`).
- `findById(id)`: returns an `Optional<Student>`, which is empty if there is no student with that id.
- `existsById(id)`: returns true if a student with that id exists.
- `save(student)`: inserts the student, or updates it if a student with the same id already exists.
- `deleteById(id)`: deletes a student.

And what about the two methods that we declared? Spring Data JPA builds the query from the **name** of the method: `findByNameIgnoreCase` means "find the students whose name is equal to the parameter, ignoring the case", and `findByExportedFalse` means "find the students whose exported attribute is false". Have a look at the <a target="_blank" rel="noopener noreferrer" href="https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html">documentation</a> to see all the keywords that you can use (`And`, `Or`, `LessThan`, `OrderBy`, ...).

## Service
Then, we update `StudentService` to use the new repository. Its methods stay the same, so the controller and the Camel route don't change:
{% highlight java %}
package com.example.studentsapp.services;

import com.example.studentsapp.models.Student;
import com.example.studentsapp.repositories.StudentRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
public class StudentService {
    @Autowired
    StudentRepository studentRepository;

    public List<Student> findAll() {
        return studentRepository.findAll();
    }

    public Student fetch(String id) {
        return studentRepository.findById(id).orElse(null);
    }

    @Transactional
    public boolean add(Student student) {
        if (studentRepository.existsById(student.getId())) {
            return false;
        }
        studentRepository.save(student);
        return true;
    }

    public List<Student> search(String name) {
        return studentRepository.findByNameIgnoreCase(name);
    }

    public List<Student> findNotExported() {
        return studentRepository.findByExportedFalse();
    }

    @Transactional
    public void markExported(String id) {
        studentRepository.findById(id).ifPresent(student -> student.setExported(true));
    }

    public void delete(String id) {
        studentRepository.deleteById(id);
    }
}
{% endhighlight %}
Some details:
- In `add`, why do we check `existsById` before saving? Because `save` does not fail if the student already exists: it **updates** it, overwriting the old data. Since a POST with an id that already exists must return a 409 Conflict, we check it first.
- `fetch` returns `null` when the student does not exist, as before (`orElse(null)` extracts the student from the `Optional`, or returns null if it is empty).

### Transactions
Look at the `@Transactional` annotation. A transaction is a group of operations on the database that must be executed atomically: either all of them succeed, or none of them is applied (the database is *rolled back* to the state before the transaction). For example, suppose that, when we register a user, we insert the user in a table and its address in another table: if the insertion of the address fails, we don't want to keep a user without an address.  
With `@Transactional`, Spring starts a transaction before calling the method, and commits it when the method returns (or rolls it back if the method throws an exception). In `add`, the check and the insertion are executed in the same transaction.  
Now look at `markExported`: we change the `exported` attribute, but we don't call `save`! Inside a transaction, the objects read from the database are *managed* by Hibernate: when the transaction is committed, Hibernate checks which managed objects changed, and it updates them in the database automatically (look at the logs: you will see an `update students set exported=? ...` query).  
Note that the methods of `JpaRepository` (like `save` or `findAll`) are already transactional by themselves: we need `@Transactional` only when we want to group more operations together.

## Controller
Finally, we add the links in the controller. The only changes are the `addLinks` method and the two GET methods, which call it:
{% highlight java %}
package com.example.studentsapp.controllers;

import com.example.studentsapp.models.ErrorResponse;
import com.example.studentsapp.models.Student;
import com.example.studentsapp.services.StudentService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;

import java.net.URI;
import java.util.List;

import static org.springframework.hateoas.server.mvc.WebMvcLinkBuilder.linkTo;
import static org.springframework.hateoas.server.mvc.WebMvcLinkBuilder.methodOn;

@RestController
public class StudentController {
    @Autowired
    private StudentService studentService;

    @GetMapping("/students")
    public ResponseEntity<List<Student>> getStudents() {
        List<Student> students = studentService.findAll();
        for (Student student : students) {
            addLinks(student);
        }
        return ResponseEntity.ok(students);
    }

    @GetMapping("/students/{id}")
    public ResponseEntity<Student> getStudent(@PathVariable String id) {
        Student student = studentService.fetch(id);
        if (student == null) {
            return ResponseEntity.notFound().build();
        }
        return ResponseEntity.ok(addLinks(student));
    }

    @PostMapping("/students")
    public ResponseEntity<?> addStudent(@RequestBody Student student) {
        if (!studentService.add(student)) {
            ErrorResponse error = new ErrorResponse("Student with this id already exists");
            return ResponseEntity.status(HttpStatus.CONFLICT).body(error);
        }
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}")
                .buildAndExpand(student.getId())
                .toUri();
        return ResponseEntity.created(location).build();
    }

    private Student addLinks(Student student) {
        student.add(linkTo(methodOn(StudentController.class).getStudent(student.getId())).withSelfRel());
        return student;
    }
}
{% endhighlight %}
The links are not stored in the database: `RepresentationModel` is not an entity, so Hibernate ignores its attributes.

## Edits on compose.yaml
Our application connects to `localhost:3306`. As we saw in the Docker Compose lesson, this works when we launch the application from our machine, but not inside a container, where the database is reachable at `students_db:3306`. So, as we did for the FTP server, we override the URL with an environment variable in the web service (`SPRING_DATASOURCE_URL` overrides `spring.datasource.url`):
{% highlight yaml %}
services:
  web:
    build: .
    restart: always
    ports:
      - "8080:8080"
    depends_on:
      students_db:
        condition: service_healthy
      ftp:
        condition: service_started
    environment:
      - SPRING_DATASOURCE_URL=jdbc:mysql://students_db:3306/studentsapp?createDatabaseIfNotExist=true
      - CAMEL_FTP_URI=ftp://studentsapp@ftp:21/students/export?password=stUd3nts@pp&passiveMode=true
  students_db:
    image: "mysql:8.4"
    restart: always
    ports:
      - "3306:3306"
    environment:
      - MYSQL_ROOT_PASSWORD=secret_password
    volumes:
      - students-db:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1"]
      interval: 5s
      timeout: 5s
      retries: 10
      start_period: 30s
  ftp:
    image: "delfer/alpine-ftp-server"
    restart: always
    ports:
      - "21:21"
      - "21000-21010:21000-21010"
    environment:
      - USERS=studentsapp|stUd3nts@pp
volumes:
  students-db:
{% endhighlight %}
Now, the health check that we added in the previous lesson is really useful: our application connects to the database as soon as it starts, and it would fail if the database were not ready yet.

## Build and Testing
Now we need to build the application. But be careful: `./gradlew build` also runs the tests, and the default test (`contextLoads`) starts the whole application, which now needs the database. So, first start the database (and the FTP server), and then build the application and start everything:
{% highlight bash %}
docker compose up -d students_db ftp
./gradlew build
docker compose up -d --build
{% endhighlight %}
(Alternatively, you can skip the tests with `./gradlew build -x test`.)  
In the logs of our application, we can see that Hibernate created the table for us:
{% highlight bash %}
~/IdeaProjects/StudentsApp docker compose logs web | grep Hibernate
web-1  | ... HHH000001: Hibernate ORM core version 7.4.13.Final
web-1  | Hibernate: create table students (id varchar(255) not null, exported bit not null, name varchar(255), surname varchar(255), primary key (id)) engine=InnoDB
{% endhighlight %}
### POST new Students
Let's add some students (you can use Postman, or cURL):
{% highlight bash %}
~/IdeaProjects/StudentsApp curl -i -X POST -H "Content-Type: application/json" -d '{"name": "Mario", "surname": "Rossi", "id": "859156"}' http://localhost:8080/students
HTTP/1.1 201
Location: http://localhost:8080/students/859156
~/IdeaProjects/StudentsApp curl -i -X POST -H "Content-Type: application/json" -d '{"name": "Anna", "surname": "Bianchi", "id": "87543"}' http://localhost:8080/students
HTTP/1.1 201
Location: http://localhost:8080/students/87543
~/IdeaProjects/StudentsApp curl -i -X POST -H "Content-Type: application/json" -d '{"name": "Mario", "surname": "Rossi", "id": "859156"}' http://localhost:8080/students
HTTP/1.1 409
{"message":"Student with this id already exists"}
{% endhighlight %}
In the logs, you can see the queries generated by Hibernate (`insert into students ...`), and, after at most one minute, the export of the students to the FTP server, followed by the update of the `exported` column:
{% highlight bash %}
web-1  | Hibernate: insert into students (exported,name,surname,id) values (?,?,?,?)
web-1  | Hibernate: insert into students (exported,name,surname,id) values (?,?,?,?)
web-1  | ... route1  : Exporting student 859156
web-1  | Hibernate: update students set exported=?,name=?,surname=? where id=?
web-1  | ... route1  : Exporting student 87543
web-1  | Hibernate: update students set exported=?,name=?,surname=? where id=?
{% endhighlight %}
### Check the database table
Our students are in the database. We can check it with DBeaver (as we did in the Docker Compose lesson), or directly with the MySQL client inside the database container:
{% highlight bash %}
~/IdeaProjects/StudentsApp docker compose exec students_db mysql -uroot -psecret_password studentsapp -e "SELECT id, name, surname FROM students"
id      name    surname
859156  Mario   Rossi
87543   Anna    Bianchi
{% endhighlight %}
### Check persistence
Now the most important test. Let's remove and recreate all the containers:
{% highlight bash %}
docker compose down
docker compose up -d
{% endhighlight %}
And then:
{% highlight bash %}
~/IdeaProjects/StudentsApp curl http://localhost:8080/students
[{"name":"Mario","surname":"Rossi","id":"859156","links":[{"rel":"self","href":"http://localhost:8080/students/859156"}]},{"name":"Anna","surname":"Bianchi","id":"87543","links":[{"rel":"self","href":"http://localhost:8080/students/87543"}]}]
{% endhighlight %}
Our students are still there, because they are stored in the database (and the database stores its data in a volume). And look at the logs: the Camel route says "No students to export...". The `exported` flag is stored in the database too, so the students are not exported again: we finally solved the problem that we found at the end of the Camel lesson!
## Exercises
1. Add a `DELETE /students/{id}` endpoint, which deletes a student and returns 204 (No Content), or 404 if the student does not exist.
1. Add a `name` query parameter to `GET /students` (e.g., `/students?name=mario`), which returns only the students with that name, using the `search` method of the service. Hint: look at `@RequestParam(required = false)`.
1. Stop the database (`docker compose stop students_db`) and call `GET /students`. What does the API return? Then, restart the database (`docker compose start students_db`): does the application work again?
<div class="lesson-nav">
    <div>
    Previous: <a href="{{ site.baseurl }}/docker-compose/health-checks">Docker Compose - Health Checks</a>
    </div>
</div>
