---
title: 2. Quick Start
category: 09. RabbitMQ
order: 2
exclude: false
excluded_in_search: false
---
<h2>Contents</h2>
* toc
{:toc}
Let's start a RabbitMQ container from the official image:
{% highlight bash %}
docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:4.4-management
{% endhighlight %}
We use the `management` version of the image, which also contains a web UI. We are binding two ports: one for the RabbitMQ service (5672, the AMQP port, used by our applications), and one for the web UI (15672). `-it` attaches the terminal to the container, so you can see its logs (stop it with Ctrl+C), and `--rm` removes the container when it stops. Use `-d` instead of `-it` if you want to run the container in the background.  
In this section, we will play a bit with the web UI only, to better understand how the system works.

## The RabbitMQ web UI
Open your browser at <a target="_blank" rel="noopener noreferrer" href="http://localhost:15672">localhost:15672</a>. You should see something like this (the screenshots were taken with an older version of RabbitMQ, but the interface is almost the same):
![RabbitMQ gettingstarted1]({{ site.baseurl }}/images/rabbitmq_gettingstarted_1.png)
Insert **guest** as username and **guest** as password, and log in (these are the default credentials: in production, you should create other users and remove the guest one).
![RabbitMQ gettingstarted2]({{ site.baseurl }}/images/rabbitmq_gettingstarted_2.png)
From the web interface, we can monitor the RabbitMQ instance and see, for example, how many messages are present, the memory footprint of the instance, some statistics, and the messages in a queue. We can also create exchanges, queues, and bindings: let's create a direct exchange to see how it works.
### Create an exchange
Go to the **Exchanges** tab. From here, you can see a list of exchanges (RabbitMQ adds some predefined exchanges). We can create a new exchange:
![RabbitMQ gettingstarted3]({{ site.baseurl }}/images/rabbitmq_gettingstarted_3.png)
Set **type = direct**, **name = test_exchange** and click **Add exchange**.

### Create a queue
We also need to create some queues: in our case, we create two durable queues, **test_queue_1** and **test_queue_2**. To do that, go to the **Queues and Streams** tab and fill out the form:
![RabbitMQ gettingstarted4]({{ site.baseurl }}/images/rabbitmq_gettingstarted_4.png)
### Binding queues to exchanges
What remains to do is to bind the queues to the exchange. Go to **Exchanges** and click on our exchange in the list. Then, create the bindings:
![RabbitMQ gettingstarted5]({{ site.baseurl }}/images/rabbitmq_gettingstarted_5.png)
![RabbitMQ gettingstarted6]({{ site.baseurl }}/images/rabbitmq_gettingstarted_6.png)
These bindings say that all the messages published to **test_exchange** with routing key **yellow** go to **test_queue_1**, and all the messages published to **test_exchange** with routing key **blue** go to **test_queue_2**. Remember that if the routing key of a message does not match any of the bindings, that message is discarded!
### Publish some messages
Now we publish some messages to the exchange to see how it behaves. From the page of the exchange, create and publish two messages: one with routing key **yellow** and one with routing key **blue**.
![RabbitMQ gettingstarted7]({{ site.baseurl }}/images/rabbitmq_gettingstarted_7.png)
![RabbitMQ gettingstarted8]({{ site.baseurl }}/images/rabbitmq_gettingstarted_8.png)
What happens if we publish a message with routing key **red**?
![RabbitMQ gettingstarted9]({{ site.baseurl }}/images/rabbitmq_gettingstarted_9.png)
"Message published, but not routed": no queue is bound with the routing key red, so the message is lost forever!

### Get messages
To see the messages in a queue, go to the page of the queue (from the **Queues and Streams** tab) and click on **Get Message(s)**: in queue **test_queue_1**, you should see only the yellow message, and in queue **test_queue_2**, only the blue one:
![RabbitMQ gettingstarted10]({{ site.baseurl }}/images/rabbitmq_gettingstarted_10.png)
![RabbitMQ gettingstarted11]({{ site.baseurl }}/images/rabbitmq_gettingstarted_11.png)
#### About ACK
Note the **Ack Mode** option:
![RabbitMQ gettingstarted12]({{ site.baseurl }}/images/rabbitmq_gettingstarted_12.png)
When a consumer receives a message, it must *acknowledge* it, i.e., tell RabbitMQ what happened to the message. The acknowledgment can be positive (ACK) or negative (NACK, or reject). A positive acknowledgment tells RabbitMQ that the message has been processed, so it can be removed from the queue. A negative acknowledgment says that the consumer could not process the message: RabbitMQ can put it back in the queue (*requeue*), so that it is delivered again (maybe to another consumer), or discard it (or send it to a <a target="_blank" rel="noopener noreferrer" href="https://www.rabbitmq.com/docs/dlx">Dead Letter Exchange</a>, if configured).  
The default mode of the web UI, **Nack message requeue true**, shows the message and then puts it back in the queue: this is why you can get the same message again and again. With **Automatic ack**, the message is removed from the queue as soon as you get it. We will see acknowledgments in action in the next section; more details are in the <a target="_blank" rel="noopener noreferrer" href="https://www.rabbitmq.com/docs/confirms">documentation</a>.
<div class="lesson-nav">
    <div>
    Previous: <a href="{{ site.baseurl }}/rabbitmq/introduction">RabbitMQ - Introduction</a>
    </div>
    <div>
    Next: <a href="{{ site.baseurl }}/rabbitmq/java-examples">RabbitMQ - Java Examples</a>
    </div>
</div>
