---
title: 2. Getting Started
category: 10. Kubernetes
order: 2
exclude: false
excluded_in_search: false
---

<h2>Contents</h2>
* toc
{:toc}

## Minikube
There are different tools to deploy Kubernetes clusters. For this tutorial, we use <a target="_blank" rel="noopener noreferrer" href="https://minikube.sigs.k8s.io/docs/">minikube</a>, for its simplicity and lightweightness. Minikube creates a local Kubernetes cluster with only one node: with the Docker driver (the one we use), the node is a Docker container running on your machine (with other drivers, it is a virtual machine). Minikube is meant for development, not for production environments. However, for our goal (i.e., deploy something on Kubernetes, and see this technology in action), this is enough. If you want to use Kubernetes in a production environment, you can use <a target="_blank" rel="noopener noreferrer" href="https://kops.sigs.k8s.io/">kops</a>, <a target="_blank" rel="noopener noreferrer" href="https://kubespray.io/">kubespray</a>, <a target="_blank" rel="noopener noreferrer" href="https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/">kubeadm</a>, or <a target="_blank" rel="noopener noreferrer" href="https://kubernetes.io/docs/setup/production-environment/turnkey-solutions/">provider-specific solutions</a>.
### Installation
Minikube is available for Windows, macOS, and Linux. We will use Docker as the driver for minikube.
To install minikube, follow the first step of <a target="_blank" rel="noopener noreferrer" href="https://minikube.sigs.k8s.io/docs/start/">this page</a>.
Then, we set the <a target="_blank" rel="noopener noreferrer" href="https://minikube.sigs.k8s.io/docs/drivers/docker/">docker driver</a> as the default driver:
{% highlight bash %}
minikube config set driver docker # make sure that Docker is currently running!
{% endhighlight %}

### Start minikube
You can start minikube by typing:
{% highlight bash %}
minikube start
{% endhighlight %}
The first time, it downloads the minikube base image and Kubernetes (it can take a few minutes). The output is something like:
{% highlight bash %}
* Using the docker driver based on user configuration
* Starting "minikube" primary control-plane node in "minikube" cluster
* Pulling base image v0.0.51 ...
* Downloading Kubernetes v1.37.0 preload ...
* Preparing Kubernetes v1.37.0 on containerd 2.3.4 ...
* Configuring CNI (Container Networking Interface) ...
* Verifying Kubernetes components...
  - Using image gcr.io/k8s-minikube/storage-provisioner:v5
* Enabled addons: storage-provisioner, default-storageclass
* Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
{% endhighlight %}
Note that the node runs the containers with containerd, as we said in the introduction. The whole cluster is a Docker container, named minikube: if you use Docker Desktop, you can see it in the list of the running containers:
![Kubernetes tuto1]({{ site.baseurl }}/images/kubernetes_tuto_1.png){: width="100%" }
## Kubectl
The command-line tool that lets you interact with the control plane of a Kubernetes cluster is <a target="_blank" rel="noopener noreferrer" href="https://kubernetes.io/docs/reference/kubectl/">**kubectl**</a>. If you do not have it installed, you can use the one included in minikube, by writing `minikube kubectl --` instead of `kubectl` (e.g., `minikube kubectl -- get nodes`).
### kubectl commands
1. Get a list of all the nodes in the cluster:
{% highlight bash %}
kubectl get nodes
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   54s   v1.37.0
{% endhighlight %}
In our case, we have only one node (minikube) that acts as a control-plane node (and also runs our Pods). If the status is `NotReady`, wait a few seconds: the node is still starting. Your version of Kubernetes may be different (and, in all the outputs of this page, the names of the Pods, the IP addresses, and the ages will be different).

{: start="2"}
2. Create Pods / Deployments  
A Pod is the smallest deployable unit in Kubernetes. In practice, we do not create Pods directly, but we use an abstraction over Pods, called *Deployment*. A Deployment provides declarative updates to applications, allowing the developer to describe the application's life cycle: which image to use for the app, the number of Pods, and the way in which they should be updated. To create a Deployment, use this command:
{% highlight bash %}
kubectl create deployment NAME --image=image [--dry-run] [options]
{% endhighlight %}
For example:
{% highlight bash %}
kubectl create deployment nginx-k8s --image=nginx:1.30
deployment.apps/nginx-k8s created
{% endhighlight %}
{: start="3"}
3. List Deployments  
You can get a list of all the available Deployments with:
{% highlight bash %}
kubectl get deployments
NAME        READY   UP-TO-DATE   AVAILABLE   AGE
nginx-k8s   1/1     1            1           20s
{% endhighlight %}
{: start="4"}
4. List Pods  
And we can see that our Deployment has created a Pod:
{% highlight bash %}
kubectl get pods
NAME                         READY   STATUS    RESTARTS   AGE
nginx-k8s-68745c478c-84ncg   1/1     Running   0          20s
{% endhighlight %}
A Deployment can be seen as a blueprint for creating Pods.

{: start="5"}
5. List all the commands:
{% highlight bash %}
kubectl help
{% endhighlight %}

### Scaling and self-healing
Kubernetes continuously compares the *desired state* (what we declared, e.g., "1 replica of nginx") with the *actual state* of the cluster, and acts to make them equal. Let's see it in action. First, we ask for 3 replicas of our Deployment:
{% highlight bash %}
kubectl scale deployment nginx-k8s --replicas=3
deployment.apps/nginx-k8s scaled
kubectl get pods
NAME                         READY   STATUS    RESTARTS   AGE
nginx-k8s-68745c478c-6h7sp   1/1     Running   0          8s
nginx-k8s-68745c478c-84ncg   1/1     Running   0          29s
nginx-k8s-68745c478c-9cf66   1/1     Running   0          8s
{% endhighlight %}
Kubernetes created two new Pods. Now, let's simulate a crash, by deleting one of the Pods (use one of the names in your output):
{% highlight bash %}
kubectl delete pod nginx-k8s-68745c478c-9cf66
pod "nginx-k8s-68745c478c-9cf66" deleted from default namespace
kubectl get pods
NAME                         READY   STATUS    RESTARTS   AGE
nginx-k8s-68745c478c-4xvt2   1/1     Running   0          7s
nginx-k8s-68745c478c-6h7sp   1/1     Running   0          15s
nginx-k8s-68745c478c-84ncg   1/1     Running   0          36s
{% endhighlight %}
The deleted Pod is gone, but Kubernetes immediately created a new one (`4xvt2`), because the desired state is still 3 replicas. This is called *self-healing*: with Docker Compose, the `restart` option restarts a crashed container on the same host; Kubernetes, instead, can recreate the Pod on any node of the cluster (e.g., if a whole node goes down).  
When you are done, delete the Deployment (and its Pods):
{% highlight bash %}
kubectl delete deployment nginx-k8s
{% endhighlight %}

## Deploying MongoDB and mongo-express
Let's now deploy a small application. We want to run MongoDB and expose the mongo-express admin interface.
To do so, we can define the application in a .yaml file. Create a file named **mongo.yaml**:
{% highlight yaml %}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongodb
  labels:
    app: mongodb
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongodb
  template:
    metadata:
      labels:
        app: mongodb
    spec:
      containers:
      - name: mongodb
        image: mongo:8.0
        ports:
        - containerPort: 27017
        env:
        - name: MONGO_INITDB_ROOT_USERNAME
          value: username
        - name: MONGO_INITDB_ROOT_PASSWORD
          value: secret_pwd
---
apiVersion: v1
kind: Service
metadata:
  name: mongodb-service
spec:
  selector:
    app: mongodb
  ports:
    - protocol: TCP
      port: 27017
      targetPort: 27017
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongo-express
  labels:
    app: mongo-express
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongo-express
  template:
    metadata:
      labels:
        app: mongo-express
    spec:
      containers:
      - name: mongo-express
        image: mongo-express:1.0.2
        ports:
        - containerPort: 8081
        env:
        - name: ME_CONFIG_MONGODB_URL
          value: mongodb://username:secret_pwd@mongodb-service:27017/
        - name: ME_CONFIG_BASICAUTH_USERNAME
          value: admin
        - name: ME_CONFIG_BASICAUTH_PASSWORD
          value: pass
---
apiVersion: v1
kind: Service
metadata:
  name: mongo-express-service
spec:
  selector:
    app: mongo-express
  type: NodePort
  ports:
    - protocol: TCP
      port: 8081
      targetPort: 8081
      nodePort: 30000
{% endhighlight %}
As you can see, it is quite similar to a Docker Compose .yaml file. In this .yaml, we create various Kubernetes objects, delimited by **---**.  
The first object defines the Deployment of the MongoDB instance, plus some configurations like environment variables and container ports. The **replicas** entry specifies the number of desired Pods for this specific Deployment. Increasing the number of Pods permits scaling up the application.  
Then we have a *Service* for MongoDB. Pods are created and destroyed continuously (as we saw above), and each new Pod has a different IP address: a Service gives a stable name and address to a set of Pods (selected by their labels, here `app: mongodb`), and balances the requests among them. By default, a Service is reachable only from inside the cluster: mongo-express connects to MongoDB using the name of the Service (`mongodb-service`), like we did with the service names of Docker Compose.  
We define also the Deployment and the Service of the mongo-express instance. mongo-express connects to MongoDB with the URL in `ME_CONFIG_MONGODB_URL`, and protects its web interface with the username and password in `ME_CONFIG_BASICAUTH_USERNAME` and `ME_CONFIG_BASICAUTH_PASSWORD`. Here, the Service is of type <a target="_blank" rel="noopener noreferrer" href="https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport">NodePort</a>: it is also exposed outside the cluster, on port 30000 of every node. In a cloud provider, you would usually use a Service of type <a target="_blank" rel="noopener noreferrer" href="https://kubernetes.io/docs/concepts/services-networking/service/#loadbalancer">LoadBalancer</a>, which creates an external load balancer with a public IP.  
Note that here the passwords are written in plain text in the .yaml file: in a real application, you should store them in a <a target="_blank" rel="noopener noreferrer" href="https://kubernetes.io/docs/concepts/configuration/secret/">Secret</a>.  

We can apply the configuration with:
{% highlight bash %}
kubectl apply -f mongo.yaml
deployment.apps/mongodb created
service/mongodb-service created
deployment.apps/mongo-express created
service/mongo-express-service created
{% endhighlight %}
`apply` is declarative: we describe the desired state, and Kubernetes creates (or updates) the objects to reach it. If you change the file and run the command again, Kubernetes applies only the differences. Check that the Pods are running (it can take a while, the first time, to download the images):
{% highlight bash %}
kubectl get pods,services
NAME                                 READY   STATUS    RESTARTS   AGE
pod/mongo-express-5c46f8cd9f-rlbb4   1/1     Running   0          29s
pod/mongodb-558849d8f4-rtwdr         1/1     Running   0          30s

NAME                            TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
service/kubernetes              ClusterIP   10.96.0.1        <none>        443/TCP          87s
service/mongo-express-service   NodePort    10.99.55.194     <none>        8081:30000/TCP   29s
service/mongodb-service         ClusterIP   10.101.180.134   <none>        27017/TCP        30s
{% endhighlight %}
With minikube, you can open the exposed Service in your browser by launching:
{% highlight bash %}
minikube service mongo-express-service
┌───────────┬───────────────────────┬─────────────┬───────────────────────────┐
│ NAMESPACE │         NAME          │ TARGET PORT │            URL            │
├───────────┼───────────────────────┼─────────────┼───────────────────────────┤
│ default   │ mongo-express-service │ 8081        │ http://192.168.49.2:30000 │
└───────────┴───────────────────────┴─────────────┴───────────────────────────┘
* Opening service default/mongo-express-service in default browser...
{% endhighlight %}
minikube prints the URL of the Service (the IP of the minikube node, and the port 30000 of our NodePort) and opens it in the browser. On Windows (also with WSL) and macOS, the node is not directly reachable from your machine, so minikube creates a tunnel and the URL is on `127.0.0.1` (with a random port): keep the terminal open while you use it.
Insert **admin** as username and **pass** as password (the ones in `ME_CONFIG_BASICAUTH_USERNAME` and `ME_CONFIG_BASICAUTH_PASSWORD`):
![Kubernetes tuto2]({{ site.baseurl }}/images/kubernetes_tuto_2.png){: width="100%" }
If the page does not load or shows an error, wait a few seconds and reload it: MongoDB may still be starting (you can see the logs of mongo-express with `kubectl logs deployment/mongo-express`).

### What about the data?
Create a database and a collection from mongo-express, and add a document. Then, delete the MongoDB Pod (`kubectl delete pod -l app=mongodb`, where `-l` selects the Pods by label): Kubernetes creates a new Pod, but our data is gone! As with Docker containers, the files written inside a container are lost when the container is removed. With Docker, we used volumes; in Kubernetes, we use a <a target="_blank" rel="noopener noreferrer" href="https://kubernetes.io/docs/concepts/storage/persistent-volumes/">PersistentVolumeClaim</a> (see the exercises).

### Clean up
To delete all the objects created by our file, and then stop minikube:
{% highlight bash %}
kubectl delete -f mongo.yaml
minikube stop
{% endhighlight %}
`minikube stop` keeps the cluster, so you can restart it later with `minikube start`; `minikube delete` deletes it completely.

## Exercises
1. Make the data of MongoDB persistent: create a PersistentVolumeClaim (e.g., of 1Gi), and mount it in the MongoDB container at `/data/db` (the folder where MongoDB stores its data). Then repeat the experiment of the previous section: the data must survive the deletion of the Pod.
1. Move the MongoDB username and password (and the connection URL of mongo-express, which contains them) into a Secret (look at `kubectl create secret generic` and at `valueFrom.secretKeyRef` in the environment variables of a container).
<div class="lesson-nav">
    <div>
    Previous: <a href="{{ site.baseurl }}/kubernetes/introduction">Kubernetes - Introduction</a>
    </div>
</div>
