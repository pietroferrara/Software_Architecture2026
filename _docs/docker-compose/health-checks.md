---
title: 2. Health Checks
category: 07. Docker Compose
order: 2
exclude: false
excluded_in_search: false
---
<h2>Contents</h2>
* toc
{:toc}
## Health Checks
In Docker Compose, services can depend on each other. For example, a web application that relies on a database must wait until the database is fully ready before trying to connect to it. The `depends_on` option that we used in the previous section ensures that one container **starts** after another, but it does not guarantee that the service inside it is **ready** to accept connections. MySQL, for example, needs some seconds (more at the first start, when it creates its data) before accepting connections. This can lead to errors if, for example, our web application starts querying a database that is still initializing.

Here's where health checks come in. A health check is a test command that Docker periodically runs inside a container to check its health status. If the test passes, Docker marks the container as **healthy**; if it fails too many times in a row, as **unhealthy**. Then, we can tell Compose to start a service only when the services it depends on are healthy.

## Usage example
Health checks can be added to any service in our compose.yaml file. Let's add a health check to the MySQL database, and make sure that our web application doesn't start until the database is ready:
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
Let's start from the `healthcheck` section of the database:
- `test` specifies the command that Docker runs to check if the container is healthy (`CMD` means that the command is executed directly inside the container). In this case, we use `mysqladmin ping`, which checks if the MySQL server is up and accepting connections: it succeeds even without a password, because it only checks that the server answers. We use `127.0.0.1` instead of `localhost` on purpose: during the first start, the MySQL image runs a temporary server that accepts only local (socket) connections, and with `localhost` the check could pass before the real server is ready.
- `interval`: Docker runs the test every 5 seconds.
- `timeout`: if the test takes more than 5 seconds to answer, it is considered failed.
- `retries`: if the test fails 10 times in a row, the container is marked as unhealthy.
- `start_period`: a grace period for the startup of the container: during the first 30 seconds, failed tests are not counted in the retries (but as soon as a test passes, the container is healthy).

Then, look at the `depends_on` section of the web service. The list of the previous section has been replaced by a map, where for each dependency we specify a `condition`:
- `service_healthy`: the web service starts only when the database is **healthy**, i.e., when the health check passes.
- `service_started`: the web service starts as soon as the FTP server **starts** (this is what the simple list form does). The FTP server has no health check, and anyway our Camel route handles the errors by itself, retrying at every run.

Without the condition, the health check would only change the status that we see in `docker compose ps`: it is `depends_on` with `condition: service_healthy` that makes Compose wait.  
Let's try it: restart everything with `docker compose down` and `docker compose up -d`. This time, Compose waits for the database before starting our application:
{% highlight bash %}
~/IdeaProjects/StudentsApp docker compose up -d
[+] Running 4/4
 ✔ Network studentsapp_default          Created
 ✔ Container studentsapp-ftp-1          Started
 ✔ Container studentsapp-students_db-1  Healthy
 ✔ Container studentsapp-web-1          Started
~/IdeaProjects/StudentsApp docker compose ps
NAME                        SERVICE       STATUS
studentsapp-ftp-1           ftp           Up About a minute
studentsapp-students_db-1   students_db   Up About a minute (healthy)
studentsapp-web-1           web           Up About a minute
{% endhighlight %}
Note the "(healthy)" status of the database. You can also see the results of the last health checks with `docker inspect studentsapp-students_db-1` (look for the `Health` section).  
Note that health checks are not only useful at startup: Docker keeps running them for the whole life of the container, so a database that stops answering is marked as unhealthy. Orchestrators like Kubernetes (we will see it later in the course) use the same idea to restart services that are not working.
## Exercises
1. Change the health check so that it always fails (e.g., use a wrong command), and run `docker compose up -d`. What happens to the web service? How long does it take?
1. Remove the `condition` of the database (go back to the simple list form of `depends_on`), and compare the time at which the web service starts with the time at which the database is ready (look at the logs with `docker compose logs`).
<div class="lesson-nav">
    <div>
    Previous: <a href="{{ site.baseurl }}/docker-compose/compose">Docker Compose - Introduction</a>
    </div>
</div>
