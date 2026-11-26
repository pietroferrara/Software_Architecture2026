---
title: 1. Docker Compose
category: 07. Docker Compose
order: 1
exclude: false
excluded_in_search: false
---
![Compose logo]({{ site.baseurl }}/images/compose_logo.webp)
<h2>Contents</h2>
* toc
{:toc}
<iframe width="100%" height="315" src="https://www.youtube.com/embed/px5BQ929p5s?si=z-yDjUwjZg1R-Fnj" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
## What we have seen so far
At this point, we know how to build a REST application and deploy it in a Docker container (we did it in the <a href="{{ site.baseurl }}/spring-2/spring-gradle-docker">Spring + Gradle + Docker</a> lesson). However, we lack persistence: if we restart the application, all the inserted students disappear (and, as we saw in the Camel lesson, they are also exported again).  
As we said in the Docker lessons, this is not good. We now want to add a database to store all the application data.  
To do this, we use <a target="_blank" rel="noopener noreferrer" href="https://docs.docker.com/compose/">Docker Compose</a> (in this lesson) and <a target="_blank" rel="noopener noreferrer" href="https://hibernate.org/orm/documentation/">Hibernate</a>, a JPA (Java Persistence API) implementation (in the next one).
## Docker Compose
We want to run the database server on a separate machine. This is because we don't want our database server to impact the performance of our application server directly. If our application demands more power in the future, we can scale the two servers independently. What we are going to see is a preliminary example of a distributed system. We have only one machine (our computer): we can simulate a distributed system using Docker Compose. The idea is to run our database in a separate container and link our application to it. Docker Compose helps us coordinate the communication and the life cycle of our containers.  
Docker Compose is a tool for defining and running multi-container Docker applications: instead of launching every container with a long `docker run` command, we describe all of them in a single YAML file, and we start (and stop) them together with one command. Compose is already included in Docker Desktop (and in the Docker Engine packages for Linux), and we use it with the `docker compose` command.  
Our application is made of three services: the application itself, the database, and the FTP server that we used in the Camel lesson (no need to start it by hand anymore!). Let's create this file inside our StudentsApp folder (next to the Dockerfile), with the name compose.yaml:
{% highlight yaml %}
services:
  web:
    build: .
    restart: always
    ports:
      - "8080:8080"
    depends_on:
      - students_db
      - ftp
    environment:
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
The semantics of this file is relatively straightforward. Under `services`, we define three containers:
- **web** is our application. `build: .` tells Compose to build the image from the Dockerfile in the current folder (the one we wrote in the Spring + Gradle + Docker lesson), instead of downloading it from Docker Hub. The container is exposed on port 8080, and `restart: always` restarts it if it stops (e.g., because of a crash). `depends_on` says that it depends on the database and the FTP server: Compose starts them before our application.
- **students_db** is our database. It is based on the image of MySQL version 8.4 (the current long-term support version), it exposes port 3306 (the default port of MySQL), and it has an environment variable, `MYSQL_ROOT_PASSWORD`, which contains the password of the root user of the database (the image requires it to create the database). The data of the database are stored in a volume (`students-db`), so they survive when the container is removed or recreated, as we saw in the <a href="{{ site.baseurl }}/docker/volumes">Volumes</a> lesson. Named volumes must be declared in the top-level `volumes` section.
- **ftp** is the same FTP server of the Camel lesson: the options are the ones we passed to `docker run`.

### Networking
Look at the `environment` section of the web service. In the Camel lesson, our application connected to the FTP server on `localhost`. But now, the application runs inside a container, and inside a container `localhost` is the container itself (where there is no FTP server)!  
Compose solves this problem for us: it creates a network for our application, and connects all the containers to it. Inside this network, every container can reach the other ones by using the **name of the service** as the host name. So, our application can reach the FTP server at `ftp:21`, and the database at `students_db:3306`.  
To tell our application to use `ftp` instead of `localhost`, we don't need to change the code (or application.properties): Spring Boot lets us override any property with an environment variable, whose name is the name of the property, in uppercase, with the dots replaced by underscores. So, `CAMEL_FTP_URI` overrides `camel.ftp.uri`. In this way, the same application connects to `localhost` when we launch it from our IDE, and to `ftp` when it runs inside Compose.  
Note that the ports mapped with `ports` are needed only to reach the containers **from our machine** (e.g., from the browser, or from a database client): containers in the same network can always talk to each other.

## Running the application
Remember that our Dockerfile copies the `.jar` file of our application, so first we need to build it:
{% highlight bash %}
./gradlew build
{% endhighlight %}
Then, with the command **docker compose up -d**, we start our multi-container application (`-d` runs it in the background, as in `docker run`):
{% highlight bash %}
~/IdeaProjects/StudentsApp docker compose up -d
[+] Running 3/3
 ✔ students_db Pulled
 ✔ ftp Pulled
[+] Building 2.1s (7/7) FINISHED
 => [web internal] load build definition from Dockerfile
 => [web 1/2] FROM docker.io/library/eclipse-temurin:17-jre
 => [web 2/2] COPY build/libs/*.jar app.jar
 => [web] exporting to image
[+] Running 6/6
 ✔ Network studentsapp_default          Created
 ✔ Volume "studentsapp_students-db"     Created
 ✔ Container studentsapp-ftp-1          Started
 ✔ Container studentsapp-students_db-1  Started
 ✔ Container studentsapp-web-1          Started
{% endhighlight %}
Compose downloads the images of MySQL and of the FTP server, builds the image of our application, and creates the network, the volume, and the containers. Note the names: Compose prefixes everything with the name of the project, i.e., the name of the folder (studentsapp). Let's check if everything is fine: (some columns are omitted)
{% highlight bash %}
~/IdeaProjects/StudentsApp docker compose ps
NAME                        SERVICE       STATUS
studentsapp-ftp-1           ftp           Up About a minute
studentsapp-students_db-1   students_db   Up About a minute
studentsapp-web-1           web           Up About a minute
{% endhighlight %}
You can also see the containers, grouped under the studentsapp project, in the Containers tab of Docker Desktop. Now, add some students with a POST to <a target="_blank" rel="noopener noreferrer" href="http://localhost:8080/students">localhost:8080/students</a>, as usual, and look at the logs of our application:
{% highlight bash %}
~/IdeaProjects/StudentsApp docker compose logs -f web
...
web-1  | ... route1  : Exporting student 32412
web-1  | ... route1  : Exporting student 859156
web-1  | ... route1  : No students to export...
{% endhighlight %}
The students are exported to the FTP server, which our application reaches through the Compose network. Some other useful commands:
- `docker compose logs <service>`: shows the logs of a service (`-f` keeps following them). Without the service name, it shows the logs of all the services.
- `docker compose stop` and `docker compose start`: stop and restart the containers, without removing them.
- `docker compose down`: stops and **removes** the containers and the network. Volumes are not removed, so the data of the database are safe (add `-v` to remove the volumes too).
- `docker compose up -d --build`: rebuilds the image of our application before starting it. Remember to use it (after `./gradlew build`) each time you change the code, otherwise Compose keeps using the old image.

## Testing the database
Our application does not use the database yet (we will do it in the next lesson). To see our database in action, we can use a client like <a target="_blank" rel="noopener noreferrer" href="https://dbeaver.io/">DBeaver</a> and try to connect to the server (on localhost, port 3306, thanks to the `ports` mapping) and create a database. The first thing to do is to create a new connection and download the MySQL driver:
![DBeaver new connection]({{ site.baseurl }}/images/dcjpa_compose_2.png)
Then, we can configure the connection (user root, and the password that we set in `MYSQL_ROOT_PASSWORD`):
![DBeaver connection settings]({{ site.baseurl }}/images/dcjpa_compose_3.png)
If DBeaver shows the error "Public Key Retrieval is not allowed", go to the Driver properties tab and set `allowPublicKeyRetrieval` to `true` (MySQL 8 uses a more secure authentication method by default, which requires this option when the connection is not encrypted).  
Now we can test the database (for example, adding a database and a table):
![DBeaver create table]({{ site.baseurl }}/images/dcjpa_compose_4.png)
![DBeaver table]({{ site.baseurl }}/images/dcjpa_compose_5.png)
Everything works! Try to run `docker compose down` and then `docker compose up -d`: the containers are new, but the database and the table are still there, because they are stored in the volume.  
In the next section, we will see how to make sure that our application starts only when the database is ready, and in the next lesson, how to use Hibernate to connect our web application to the database.
<div class="lesson-nav">
    <div>
    Next: <a href="{{ site.baseurl }}/docker-compose/health-checks">Docker Compose - Health Checks</a>
    </div>
</div>
