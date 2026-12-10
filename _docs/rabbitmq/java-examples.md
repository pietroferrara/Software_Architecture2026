---
title: 3. Java examples
category: 09. RabbitMQ
order: 3
exclude: false
excluded_in_search: false
---
<h2>Contents</h2>
* toc
{:toc}
Here, we will see two examples of integrating RabbitMQ: a plain Java integration, and a Spring integration inside our Students App.

## Java Example
Start the RabbitMQ container of the previous section (if it is not running). Then, create a new Java project (with Gradle, as we did in the Gradle lesson) and add the dependency of the <a target="_blank" rel="noopener noreferrer" href="https://www.rabbitmq.com/client-libraries/java-client">RabbitMQ Java client</a>:
{% highlight kotlin %}
dependencies {
    implementation("com.rabbitmq:amqp-client:5.38.0")
}
{% endhighlight %}
### Publisher
Now create a Publisher class:
{% highlight java %}
package org.example;

import com.rabbitmq.client.BuiltinExchangeType;
import com.rabbitmq.client.Channel;
import com.rabbitmq.client.Connection;
import com.rabbitmq.client.ConnectionFactory;

import java.util.Date;
import java.util.Random;

public class Publisher {
    public static void main(String[] args) throws Exception {
        Random rng = new Random();
        ConnectionFactory factory = new ConnectionFactory();
        factory.setHost("localhost");
        Connection connection = factory.newConnection();
        Channel channel = connection.createChannel();
        channel.exchangeDeclare("TEST_JAVA_EXCHANGE", BuiltinExchangeType.DIRECT, true);
        channel.queueDeclare("QUEUE_YELLOW", true, false, false, null);
        channel.queueDeclare("QUEUE_BLUE", true, false, false, null);
        channel.queueBind("QUEUE_YELLOW", "TEST_JAVA_EXCHANGE", "yellow");
        channel.queueBind("QUEUE_BLUE", "TEST_JAVA_EXCHANGE", "blue");
        while (true) {
            String routingKey = rng.nextBoolean() ? "yellow" : "blue";
            String message = routingKey + " " + new Date();
            channel.basicPublish("TEST_JAVA_EXCHANGE", routingKey, null, message.getBytes());
            System.out.println("Sent '" + message + "'");
            Thread.sleep(5000);
        }
    }
}
{% endhighlight %}
In this main method, we:
1. Create a connection to our RabbitMQ instance (on localhost, default port 5672, user guest), and a *channel*: a lightweight "virtual connection" inside the connection, through which we send our commands.
2. Declare the exchange (direct and durable), the queues (the parameters of `queueDeclare` are: name, durable, exclusive, auto delete, and arguments), and the bindings. Declaring is an idempotent action: if the exchange (or queue, or binding) already exists in RabbitMQ with the same attributes, nothing happens. Declaring before using them ensures that they exist.
3. Publish a message to the exchange every 5 seconds, endlessly. The routing key (yellow or blue) is chosen randomly.

Launch the program (e.g., from IntelliJ, with the green arrow next to the main method):
{% highlight bash %}
Sent 'blue Thu Dec 10 09:39:00 CET 2026'
Sent 'yellow Thu Dec 10 09:39:05 CET 2026'
Sent 'blue Thu Dec 10 09:39:10 CET 2026'
...
{% endhighlight %}
(You can ignore the warnings of SLF4J, the logging library used by the client.) Now, open the RabbitMQ web UI and have a look at the queues:
![RabbitMQ examples2]({{ site.baseurl }}/images/rabbitmq_examples_2.png)
![RabbitMQ examples3]({{ site.baseurl }}/images/rabbitmq_examples_3.png)

### Consumers
We now write a new Java class for a Consumer:
{% highlight java %}
package org.example;

import com.rabbitmq.client.*;

public class ConsumerYellow {
    public static void main(String[] args) throws Exception {
        ConnectionFactory factory = new ConnectionFactory();
        factory.setHost("localhost");
        Connection connection = factory.newConnection();
        Channel channel = connection.createChannel();
        channel.exchangeDeclare("TEST_JAVA_EXCHANGE", BuiltinExchangeType.DIRECT, true);
        channel.queueDeclare("QUEUE_YELLOW", true, false, false, null);
        channel.queueBind("QUEUE_YELLOW", "TEST_JAVA_EXCHANGE", "yellow");
        channel.basicQos(1);
        DeliverCallback deliverCallback = (consumerTag, delivery) -> {
            String message = new String(delivery.getBody());
            // simulate processing time
            try {
                Thread.sleep(1500);
            } catch (InterruptedException e) {
                throw new RuntimeException(e);
            }
            System.out.println("[" + delivery.getEnvelope().getRoutingKey() + "] Received: " + message);
            channel.basicAck(delivery.getEnvelope().getDeliveryTag(), false);
        };
        channel.basicConsume("QUEUE_YELLOW", false, deliverCallback, consumerTag -> {});
    }
}
{% endhighlight %}
The consumer declares the same exchange, queue, and binding (in this way, it works even if it starts before the publisher), and then it starts consuming the messages of the yellow queue with `basicConsume`: RabbitMQ *pushes* the messages to our consumer, and the client library calls our `deliverCallback` for each of them (in a separate thread: this is why the main method ends, but the program keeps running). The last parameter is a callback called if the consumer is cancelled (we do nothing).  
Then, create a ConsumerBlue class for the blue queue: it is the same code, just replace QUEUE_YELLOW with QUEUE_BLUE, yellow with blue, and use a different processing time (e.g., 1000 milliseconds). Run all three programs (Publisher, ConsumerYellow, and ConsumerBlue): we have three different processes that interact with the RabbitMQ instance.
{% highlight bash %}
[yellow] Received: yellow Thu Dec 10 09:39:05 CET 2026
[yellow] Received: yellow Thu Dec 10 09:39:20 CET 2026
...
{% endhighlight %}
Try also to start two instances of ConsumerYellow: RabbitMQ distributes the messages of the queue among them (*round-robin*), so each message is processed by only one consumer. This is how we can scale the processing of messages: if a queue grows too much, we add more consumers.

### Acknowledgments and prefetch
Look at the second parameter of `basicConsume`: it is `autoAck`, and we set it to `false`. This means that our consumer must acknowledge every message explicitly, with `basicAck`, after processing it. Until then, the message is *unacknowledged*: if our consumer crashes before the ack, RabbitMQ puts the message back in the queue and delivers it again, so it is not lost. With `autoAck` set to `true`, instead, RabbitMQ considers a message acknowledged as soon as it is sent to the consumer: it is simpler, but if the consumer crashes, all the messages that it received and did not process yet are lost.  
Now look at `basicQos(1)`: it sets the <a target="_blank" rel="noopener noreferrer" href="https://www.rabbitmq.com/docs/consumer-prefetch">prefetch</a>, i.e., the maximum number of unacknowledged messages that RabbitMQ sends to this consumer. With 1, the consumer receives the next message only after it acknowledges the previous one, while all the other messages wait in the queue (where another consumer can take them). Note that the prefetch has no effect with `autoAck` set to `true`: in that case, RabbitMQ sends *all* the messages of the queue to the consumer as fast as it can.  
Let's see it in action: stop the consumers, let the publisher run for a while, and then start ConsumerYellow. In the web UI, the yellow queue has 1 Unacked message (the one in processing), and the others are Ready. Now stop ConsumerYellow while it is processing a message: the Unacked message goes back to the Ready ones. Try the same with `autoAck` set to `true`: the queue empties immediately, and the messages are lost when you stop the consumer.  
You can increase the prefetch (e.g., `channel.basicQos(5)`) to let a consumer process more messages at once, or to reduce the waiting time between messages.

## Spring Example
Now let's turn back to our Students App. Let's say that we want to notify other services every time a new student is created (for example, a service that sends a welcome email, or that logs the students): our application publishes a message with the new student to RabbitMQ, and the other services can consume it when they want, without our application knowing them. Spring provides an integration with RabbitMQ, <a target="_blank" rel="noopener noreferrer" href="https://spring.io/projects/spring-amqp">Spring AMQP</a>.
### Gradle dependencies
Add the AMQP starter (and its test starter) to the dependencies of our Students App:
{% highlight kotlin %}
implementation("org.springframework.boot:spring-boot-starter-amqp")
testImplementation("org.springframework.boot:spring-boot-starter-amqp-test")
{% endhighlight %}
### application.properties
{% highlight bash %}
spring.rabbitmq.host=localhost
spring.rabbitmq.port=5672
{% endhighlight %}
These are the default values (and the default user is guest), so they are optional: we write them to make clear where our application connects.
### compose.yaml
We add RabbitMQ to our compose.yaml (stop the RabbitMQ container of the previous section first, otherwise the ports are already in use). As we did for the database, we add a health check, and we override the host of RabbitMQ with an environment variable:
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
      students_rabbitmq:
        condition: service_healthy
    environment:
      - SPRING_DATASOURCE_URL=jdbc:mysql://students_db:3306/studentsapp?createDatabaseIfNotExist=true
      - CAMEL_FTP_URI=ftp://studentsapp@ftp:21/students/export?password=stUd3nts@pp&passiveMode=true
      - SPRING_RABBITMQ_HOST=students_rabbitmq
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
  students_rabbitmq:
    image: "rabbitmq:4.4-management"
    restart: always
    ports:
      - "5672:5672"
      - "15672:15672" # web UI
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "-q", "ping"]
      interval: 5s
      timeout: 10s
      retries: 10
      start_period: 30s
volumes:
  students-db:
{% endhighlight %}
### Configuration
Create a Java package named **amqp** and write this Java class:
{% highlight java %}
package com.example.studentsapp.amqp;

import org.springframework.amqp.core.Binding;
import org.springframework.amqp.core.BindingBuilder;
import org.springframework.amqp.core.Queue;
import org.springframework.amqp.core.TopicExchange;
import org.springframework.amqp.support.converter.JacksonJsonMessageConverter;
import org.springframework.amqp.support.converter.MessageConverter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AMQPConf {

    public static final String STUDENTS_TOPIC_EXCHANGE = "students-exchange";
    public static final String POST_STUDENTS_ROUTING_KEY = "post-students";
    public static final String POST_STUDENTS_QUEUE = "post-students";

    @Bean
    public Queue postStudentsQueue() {
        return new Queue(POST_STUDENTS_QUEUE);
    }

    @Bean
    public TopicExchange studentsExchange() {
        return new TopicExchange(STUDENTS_TOPIC_EXCHANGE);
    }

    @Bean
    public Binding bindingPostStudents(Queue postStudentsQueue, TopicExchange studentsExchange) {
        return BindingBuilder.bind(postStudentsQueue).to(studentsExchange).with(POST_STUDENTS_ROUTING_KEY);
    }

    @Bean
    public MessageConverter jsonMessageConverter() {
        return new JacksonJsonMessageConverter();
    }
}
{% endhighlight %}
`@Configuration` tells Spring that this class defines some beans, with the methods annotated with `@Bean`: Spring calls them during the bootstrap of the application, and keeps the returned objects. Here we define:
- the queue (`post-students`, durable by default), the topic exchange (`students-exchange`), and the binding between them, with routing key `post-students`. Spring declares them on RabbitMQ automatically, as soon as our application connects to it. Note that Spring opens the connection only when it is needed, i.e., in our case, when we send the first message: so, do not worry if you do not see the queue in the web UI before creating the first student.
- a `MessageConverter` that converts our Java objects into JSON (using Jackson, the same library that Spring uses for our REST API), so we can send a `Student` directly.

### Service
Then, in our `StudentService`, we publish the new student on RabbitMQ. We need a <a target="_blank" rel="noopener noreferrer" href="https://docs.spring.io/spring-amqp/reference/amqp/template.html">RabbitTemplate</a>, which Spring creates for us (using our message converter):
{% highlight java %}
package com.example.studentsapp.services;

import com.example.studentsapp.amqp.AMQPConf;
import com.example.studentsapp.models.Student;
import com.example.studentsapp.repositories.StudentRepository;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
public class StudentService {
    @Autowired
    StudentRepository studentRepository;

    @Autowired
    RabbitTemplate rabbitTemplate;

    @Transactional
    public boolean add(Student student) {
        if (studentRepository.existsById(student.getId())) {
            return false;
        }
        studentRepository.save(student);
        rabbitTemplate.convertAndSend(AMQPConf.STUDENTS_TOPIC_EXCHANGE, AMQPConf.POST_STUDENTS_ROUTING_KEY, student);
        return true;
    }

    // the other methods are unchanged
}
{% endhighlight %}
`convertAndSend` converts the student into JSON and publishes it to our exchange, with our routing key. Note that we publish only when the student is actually created: if the id already exists, we return false (and the controller returns 409) without publishing anything.

### Testing
Build the application and launch the containers with Docker Compose (as in the JPA lesson, the tests of `./gradlew build` need the database running, or you can skip them with `-x test`):
{% highlight bash %}
docker compose up -d students_db ftp students_rabbitmq
./gradlew build
docker compose up -d --build
{% endhighlight %}
Then, create some students:
{% highlight bash %}
~/IdeaProjects/StudentsApp curl -i -X POST -H "Content-Type: application/json" -d '{"name": "Mario", "surname": "Rossi", "id": "859156"}' http://localhost:8080/students
HTTP/1.1 201
Location: http://localhost:8080/students/859156
~/IdeaProjects/StudentsApp curl -i -X POST -H "Content-Type: application/json" -d '{"name": "Anna", "surname": "Bianchi", "id": "87543"}' http://localhost:8080/students
HTTP/1.1 201
Location: http://localhost:8080/students/87543
{% endhighlight %}
Open the web UI (<a target="_blank" rel="noopener noreferrer" href="http://localhost:15672">localhost:15672</a>): in the **Queues and Streams** tab, the `post-students` queue has 2 messages. Click on the queue and get a message:
{% highlight bash %}
Exchange          students-exchange
Routing Key       post-students
Properties        delivery_mode: 2
                  headers: __TypeId__: com.example.studentsapp.models.Student
                  content_encoding: UTF-8
                  content_type: application/json
Payload           {"name":"Mario","surname":"Rossi","id":"859156","links":[]}
{% endhighlight %}
The payload is our student in JSON (`links` is empty, because we add the links only in the controller, and `exported` is hidden by `@JsonIgnore`). `delivery_mode: 2` means that the message is persistent: since the queue is durable too, the message survives a restart of RabbitMQ. The `__TypeId__` header, added by the message converter, contains the Java class of the payload: a Spring consumer can use it to convert the JSON back into an object (if the consumer does not specify the type in another way).

### What if RabbitMQ is down?
Try to stop RabbitMQ (`docker compose stop students_rabbitmq`) and create a new student: the API returns 500, and the student is **not** saved in the database. Why? `convertAndSend` throws an exception, and since `add` is `@Transactional`, the transaction is rolled back. Restart RabbitMQ (`docker compose start students_rabbitmq`), wait a few seconds, and the same request works.  
This is good, because the database and the messages stay consistent. But the opposite can also happen: the message is sent, and then the commit to the database fails, so the other services receive a student that does not exist. Keeping a database and a message broker consistent is a classic problem of distributed systems (look for the *transactional outbox* pattern if you are curious).
## Exercises
1. Write a consumer that processes the queue **post-students** (for example, it prints the received students). You can use whatever language you want. Write a Docker image for this consumer application, and add it as a service to the Docker Compose. If you write it in Java with Spring, look at the `@RabbitListener` annotation (hint: define a `JacksonJsonMessageConverter` bean, as we did in `AMQPConf`, and use your own `Student` class as the parameter of the listener method: Spring converts the JSON into the type of the parameter). If you want to experiment with other languages, you can use, for example, <a target="_blank" rel="noopener noreferrer" href="https://pika.readthedocs.io/en/stable/">pika</a> for Python, <a target="_blank" rel="noopener noreferrer" href="https://www.npmjs.com/package/amqplib">amqplib</a> for NodeJS, or <a target="_blank" rel="noopener noreferrer" href="https://github.com/rabbitmq/amqp091-go">amqp091-go</a> for Go.
1. Add a second queue, bound to the same exchange with the same routing key, and create some students. What happens? Which exchange type would you use if every service had its own queue and should receive all the messages?
<div class="lesson-nav">
    <div>
    Previous: <a href="{{ site.baseurl }}/rabbitmq/quick-start">RabbitMQ - Quick Start</a>
    </div>
</div>
