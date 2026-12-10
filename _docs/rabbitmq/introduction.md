---
title: 1. Introduction
category: 09. RabbitMQ
order: 1
exclude: false
excluded_in_search: false
---
![RabbitMQ logo]({{ site.baseurl }}/images/rabbitmq_logo.png)
<h2>Contents</h2>
* toc
{:toc}
<iframe width="100%" height="315" src="https://www.youtube.com/embed/TgBm_bdzGg8?si=O4EP-CMjjiuiaPHH" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
## What is RabbitMQ
<a target="_blank" rel="noopener noreferrer" href="https://www.rabbitmq.com">RabbitMQ</a> is an open-source message-broker software that implements various message-passing protocols, such as the Advanced Message Queuing Protocol (AMQP), the Streaming Text Oriented Messaging Protocol (STOMP), and MQ Telemetry Transport (MQTT). It is one of the most popular open-source message brokers.  

### The AMQP Protocol
AMQP is an open standard protocol for message-oriented middleware.  
RabbitMQ was originally developed to support AMQP version 0-9-1, an early version of the protocol that is quite different from the standard AMQP 1.0 specification. Since RabbitMQ 4.0, AMQP 1.0 is supported natively too, but AMQP 0-9-1 is still the most used one, and its model (exchanges, queues, and bindings) is the one we describe here.  

### The AMQP model
There are three main types of components:
- **Exchange**: receives messages from publisher applications and routes them to message queues, based on some criteria.
- **Message queue**: stores messages until they are safely processed by a consuming client application.
- **Binding**: defines the relationship between a message queue and an exchange, and provides the message routing criteria.

Publishers publish messages in an Exchange. The exchange then takes its messages and routes them into zero or more queues. The routing algorithm used depends on the exchange type and binding rules. 
![RabbitMQ intro1]({{ site.baseurl }}/images/rabbitmq_intro_1.png)
## Exchange types
An exchange could be:
- **Direct**: A direct exchange delivers messages to queues based on the message routing key: a queue binds to the exchange with a routing key *K*; when a message with routing key R arrives at the direct exchange, the exchange will route it to the queue if K = R (and to all the queues bound with K = R, if there is more than one).
![RabbitMQ intro2]({{ site.baseurl }}/images/rabbitmq_intro_2.png)
Consider the example depicted in the image: all the messages published in the *images*  exchange that have routing key *images.archive* flow in queues *archiver1* and *archiver2*. All the messages that have routing key *images.crop* go in queue *cropper*. All the messages that have routing key *images.resize* flow in queue *resizer*.
- **Fanout**: A fanout exchange routes messages to all of the queues that are bound to it (the routing key is ignored). This type of exchange is ideal for broadcasting messages.
![RabbitMQ intro3]({{ site.baseurl }}/images/rabbitmq_intro_3.png)
- **Topic**: A topic exchange routes messages to one or many queues based on matching between a message routing key and the pattern that was used to bind a queue to an exchange. Messages sent to a topic exchange must have the routing key defined as a list of words, delimited by dots. Binding keys follow the same mechanism, but in addition, can contain stars (\*, which substitute exactly one word) or hashes (#, which substitute zero or more words). To better understand the topic exchange, consider this example: we have a routing key consisting of three words, "**speed.colour.species**". Messages describe animals, and the words of the message routing key define some characteristics of the animal: the speed (quick, lazy), the colour (orange, pink, ...), and the species (rabbit, elephant, fox, ...). We have two Queues, Q1 and Q2. Q1 is bound to the exchange with binding key **\*.orange.\***, and Q2 with **\*.\*.rabbit** and **lazy.#**. 
These bindings mean that queue Q1 receives all the orange animals, and queue Q2 receives all the rabbits and all the lazy animals. For example:
- **quick.orange.fox** goes only to Q1;
- **lazy.brown.fox** and **quick.pink.rabbit** go only to Q2;
- **quick.orange.rabbit** and **lazy.orange.elephant** go to both queues. Note that **lazy.orange.rabbit** matches both bindings of Q2, but Q2 receives it only once;
- **quick.brown.fox** does not match any binding, so it is discarded (i.e., it is not delivered to any queue).



![RabbitMQ intro4]({{ site.baseurl }}/images/rabbitmq_intro_4.png){: width="100%" }
- **Headers**: A headers exchange routes messages based on the values of some headers of the message, instead of the routing key (which is ignored).

Generally, exchanges have some attributes:
- **Name**
- **Durability**: says whether the exchange survives a restart of the broker, or not.
- **Auto delete**: says whether the exchange must be deleted when the last queue is unbound from it, or not.
- **Arguments**: optional, custom attributes (e.g., used by plugins).

More details <a target="_blank" rel="noopener noreferrer" href="https://www.rabbitmq.com/tutorials/amqp-concepts">here</a>.
## Queues
In RabbitMQ, a queue is an ordered collection of messages. Messages are enqueued and dequeued in a FIFO (First In, First Out) manner. However, the ordering of messages can be affected by message priorities or requeueing. Queues, like exchanges, have attributes:
- **Name**
- **Durability**: says whether the queue survives a restart of the broker. Note that, to survive a restart, the messages must also be published as *persistent*. Non-durable (*transient*) queues are deprecated: since RabbitMQ 4.0, they are refused by default, unless they are also exclusive: in this course, we always use durable queues.
- **Exclusive**: the queue can be used by only one connection, and it is removed when that connection closes.
- **Auto delete**: a queue that has had at least one consumer is deleted when the last consumer unsubscribes.
- **Arguments**: like for exchanges.

RabbitMQ also offers different types of queues: *classic* queues (the default, the ones that we use in this course), *quorum* queues (replicated on more nodes of a RabbitMQ cluster, recommended when data safety is important), and *streams* (append-only logs, where messages are not removed when they are consumed). Other information about queues can be found <a target="_blank" rel="noopener noreferrer" href="https://www.rabbitmq.com/docs/queues">here</a>.  

In the next section, we will start a "dockerized" instance of RabbitMQ to see how it works.
<div class="lesson-nav">
    <div>
    Next: <a href="{{ site.baseurl }}/rabbitmq/quick-start">RabbitMQ - Quick Start</a>
    </div>
</div>
