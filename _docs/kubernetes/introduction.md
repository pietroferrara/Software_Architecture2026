---
title: 1. Introduction
category: 10. Kubernetes
order: 1
exclude: false
excluded_in_search: false
---

![Kubernetes logo]({{ site.baseurl }}/images/kubernetes_logo.jpg)
<h2>Contents</h2>
* toc
{:toc}
<iframe width="100%" height="315" src="https://www.youtube.com/embed/EaAmx4ptiIg?si=wBZlpURZCbsGNlfy" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
In this lesson, we present Kubernetes, a container orchestration tool. But what is a container orchestrator? We will see it in a moment.

## Monolithic vs Microservices
We recap briefly the <a target="_blank" rel="noopener noreferrer" href="https://www.atlassian.com/microservices/microservices-architecture/microservices-vs-monolith">difference between a Monolithic and Microservices architecture</a>.
![Kubernetes intro1]({{ site.baseurl }}/images/kubernetes_introduction_1.jpeg){: width="100%" }
### Monolithic
In a Monolithic application, all the functionalities are on a single deployable artifact. In big applications, a monolithic approach leads to a single huge codebase, and since everything has to roll out all together, deployments can take a long time. In addition to this, it could be the case that different parts of the application are managed by different teams and this can lead to additional complexity during deployment and to scaling issues (if you have a bottleneck on a single area you need to throw resources at the whole application, and this could lead to over-provisioning issues).
### Microservices
In a Microservices Architecture, instead of having a very huge application, each piece of functionality is split apart into smaller individual artifacts. If an update is necessary, you can update only the affected service. You can also scale up a single service on demand, instead of the overall application.  
Having one machine for each service would require a lot of resources and hosts. One could choose a containerized approach (for example, using docker), where you have a process inside a machine that permits you to create and manage containers.
![Kubernetes intro2]({{ site.baseurl }}/images/kubernetes_introduction_2.jpeg){: width="100%" }
We saw some Docker examples in the previous lessons, but how can we instruct containers to communicate with each other?
## Container orchestration
We met **Docker Compose**, a tool that permits the creation of a microservices-based application on a single host. But in reality, we often have an application with services distributed over more than one host. To manage all these services, and to permit a smooth integration between them, we can use a **container orchestration** tool like Kubernetes.
## What is Kubernetes
<a target="_blank" rel="noopener noreferrer" href="https://kubernetes.io/">Kubernetes</a> (aka K8s) is a container orchestrator: it is an open-source platform used for managing containerized workloads and services. It lets you run distributed systems resiliently, enabling scaling and failover capabilities. As a container orchestrator, it helps containers to work together and simplifies the deployment of an application.
Kubernetes works on a **cluster**: a set of computers (called *nodes*) that are connected to work as a single unit.
The containers of the application run on the nodes of the cluster, and Kubernetes automates their distribution and scheduling across the cluster.
In other words: a container runtime (like Docker, which we used so far) runs the containers of a single machine, while Kubernetes coordinates the container runtimes of all the machines of the cluster.
### Cluster
A Kubernetes cluster is composed of:
1. **Control Plane**: an entity that manages the cluster, coordinating activities such as scaling, updating, and scheduling.
2. **Nodes**: a node is a virtual machine (VM) or a physical computer that serves as a worker machine in a cluster. Each node has a process called **kubelet** that manages the node and communicates with the control plane. Inside nodes runs a container runtime that handles container operations: today, it is usually <a target="_blank" rel="noopener noreferrer" href="https://containerd.io/">containerd</a> or <a target="_blank" rel="noopener noreferrer" href="https://cri-o.io/">CRI-O</a> (Kubernetes stopped supporting Docker Engine as a runtime directly in version 1.24). Do not worry: the images that we build with Docker are standard (OCI) images, so they run on these runtimes too.  
An important concept in Kubernetes is the **Pod**: a Pod is a group of one or more containers, with shared storage, namespaces, and resources, and a specification for how to run containers. Containers in a Pod are automatically co-located and co-scheduled on the same physical or virtual machine in the cluster (they run in the same shared context). The idea is to use a Pod to model an application-specific logical host (a Pod should contain one or more containers that are relatively coupled). 

![Kubernetes intro3]({{ site.baseurl }}/images/kubernetes_introduction_3.svg){: width="100%" }
![Kubernetes intro4]({{ site.baseurl }}/images/kubernetes_introduction_4.svg){: width="100%" }

#### Control Plane Components
The Control Plane makes global decisions about the cluster and detects and responds to cluster events. Components of the Control Plane can run on any machine in the cluster. Control Plane Components are:
1. **kube-apiserver**: this component is the front end for the Kubernetes control plane. 
2. **etcd**: it is a distributed key-value store used to hold and manage critical information about the overall cluster.
3. **kube-scheduler**: this component has the duty to assign a node to newly created Pods, taking into account some factors like data locality, inter-workload interference, constraints on hardware or software, etc.
4. **kube-controller-manager**: it runs the *controllers*. A controller is a control loop that watches the state of the cluster (through the kube-apiserver) and makes changes to move the current state towards the desired state. For example, the Node controller notices and responds when nodes go down, and other controllers make sure that the right number of Pods of a Deployment is running (we will see it in action in the next section).
5. **cloud-controller-manager**: the <a target="_blank" rel="noopener noreferrer" href="https://kubernetes.io/docs/concepts/architecture/cloud-controller/">Cloud Controller Manager</a> embeds cloud-specific control logic, letting you link your cluster to a cloud provider's API. Even if this is not a required component, a Cloud Controller Manager allows leveraging many of the cloud provider features (such as load balancing, node controller (for example enabling the capability to manage nodes from the cloud provider user interface), route controller (to manage firewall rules)).

#### Node Components
Node components run on every node in the cluster.
1. **kubelet**: this component makes sure that containers are running in a Pod.
2. **kube-proxy**: it maintains network rules on nodes, that permit communication between Pods inside or outside of the cluster.
3. **container-runtime**: it is responsible for managing the execution and lifecycle of containers within the Kubernetes environment.

More details about Cluster components can be found <a target="_blank" rel="noopener noreferrer" href="https://kubernetes.io/docs/concepts/overview/components/">here</a>.

<div class="lesson-nav">
    <div>
    Next: <a href="{{ site.baseurl }}/kubernetes/getting-started">Kubernetes - Getting Started</a>
    </div>
</div>