# OpenShift Technical Knowledge Sharing — Reference Guide

## 01 — Introduction & Container Evolution

### Source page 1

OPENSHIFT PLATFORM ENGINEERING & ADMINISTRATION Technical Knowledge Sharing Prepared and presented by R. Edwin Moses OPENSHIFT Platform Engineering & Administration Technical Knowledge Sharing Document

Introduction In this section, I’ll explain how container technology evolved. Earlier, applications ran on physical servers. Later, we moved to virtual machines to improve resource utilization. Containers became popular because they are lightweight and start quickly. Kubernetes was introduced to manage containers at scale. OpenShift is built on Kubernetes. In this session, we’ll look at how OpenShift works.

Physical Server Earlier, we used physical servers to host applications, such as backup applications and databases on AIX. The application and operating system were closely connected. Whenever we upgraded an application, we first had to check its compatibility with the operating system. If required, we had to upgrade the operating system before upgrading the application. This process increased maintenance effort and could cause downtime.

Virtual Machine After that, virtualization was introduced. We installed a hypervisor on the physical server and created multiple virtual machines. Each VM has its own operating system and application. This improved resource utilization, but every VM still required its own operating system, CPU, and memory allocation.

Container Then containers were introduced. Instead of packaging a complete operating system, we package the application binaries, libraries, and dependencies. Containers share the host's Linux kernel. That is

### Source page 2

why they are lightweight, start quickly, and use fewer resources.

Advantage ======== Better resource utilization; easier application deployment; greater portability across environments; and support for automated scaling.

Why Openshift?

Now let's see why we need to choose OpenShift instead of the traditional environment.

In a traditional environment, patching the operating system may require the application to stop, which can cause downtime. In OpenShift, we can use rolling updates and node maintenance strategies. Workloads can continue running on other available nodes, provided the application has sufficient replicas and capacity. This helps minimize downtime.

In a traditional environment, an application may be tied to a specific server. If that server goes down, the application can be affected. In OpenShift, applications run inside Pods managed by controllers. If a Pod fails, its owning controller, such as a ReplicaSet, works to create a replacement. If a worker node fails, the Pod can be recreated on another eligible node, subject to scheduling and storage constraints. This improves flexibility and availability.

Now you may have another question?

Why do we choose OpenShift instead of plain Kubernetes?

The first reason is consistency. OpenShift provides a consistent platform across on-premises environments, AWS, Azure, GCP, and edge locations.

The second reason is enterprise support. Red Hat provides support for the platform, giving organizations a single vendor for support across the OpenShift stack.

OpenShift also provides strong security features. It uses Red Hat Enterprise Linux CoreOS (RHCOS), an immutable operating system, SELinux for mandatory access control, and Security Context Constraints (SCCs) to control container privileges.

Because of these security features and enterprise support, we choose OpenShift.

**Visual references from the original document:**

![Original document page 1](assets/page-previews/page-01.png)

## 02 — OpenShift Architecture

### Source page 3

OpenShift Architecture

Introduction Now let's understand the OpenShift architecture. At a high level, it has two main parts: the Control Plane (also known as the control-plane or master nodes) and the Worker Nodes. I'll explain the key components one by one.

etcd etcd is the Kubernetes key-value database. It stores cluster data, including configuration and the desired and observed state of resources. When the API Server accepts and persists a change, the updated cluster data is stored in etcd.

For example, when I create a Deployment with three replicas, the desired configuration is stored in etcd through the API Server.

Kube API Server The Kubernetes API Server is the entry point for the Kubernetes API. User requests and requests from cluster components are handled through the API Server. It validates requests, applies authentication and authorization, and reads or updates cluster state in etcd.

Example:

### Source page 4

For example, when I log in to the OpenShift Console or run the command oc get pods, the request is handled by the API Server.

Kube Scheduler The Scheduler's job is to decide where an unscheduled Pod should run. It considers factors such as available node resources, the Pod's resource requests, scheduling constraints, and affinity rules before selecting a suitable worker node.

Example:

For example, if Worker Node 1 does not have enough available resources to satisfy a Pod's requests, the Scheduler may place the Pod on Worker Node 2 if it is eligible.

Kube Controller Manager Kubernetes follows a declarative model. We define the desired state, and controllers continuously compare it with the current state. If they detect a difference, the relevant controller takes action to move the cluster toward the desired state.

For example, if a Deployment is configured with three replicas and one Pod is no longer available, the Deployment's ReplicaSet works to create a replacement Pod.

Kubelet Kubelet runs on every worker node. It receives Pod specifications from the Control Plane and ensures that the containers described in those specifications are running. It monitors container and Pod health and works with the container runtime to start or stop containers as required.

Example:

"For example, if a container crashes on the worker node, Kubelet detects it and restarts it if the restart policy allows."

CRI-O CRI-O is the container runtime used by OpenShift. It works with kubelet through the Container Runtime Interface (CRI) to create and manage containers. The image is pulled when needed, according to the image pull policy.

Example:

**Visual references from the original document:**

![Original document page 3](assets/page-previews/page-03.png)

## 03 — Core Workload Resources

### Source page 5

"For example, if I deploy an NGINX application, CRI-O pulls the NGINX image from the container registry and starts the container on the selected worker node."

Core Workload Resources

Introduction "Now I'm going to explain the core workload resources in OpenShift. These are the resources we use to deploy and manage applications."

Deployment A Deployment is commonly used to manage stateless applications. It defines the desired application configuration, such as the container image, replica count, probes, resource requests and limits, environment variables, and other Pod settings. The Deployment manages ReplicaSets, which in turn create and maintain the Pods.

Pod A Pod is the smallest deployable unit in OpenShift. A Pod can contain one or more containers, although it commonly runs one main application container. Pods are temporary. If a Pod fails, its managing controller, such as a ReplicaSet or StatefulSet, works to create a replacement when the workload is configured to maintain the desired state.

ReplicaSet A ReplicaSet maintains the desired number of Pod replicas. For example, if I configure three replicas and one Pod becomes unavailable, the ReplicaSet works to create a replacement. In most cases, ReplicaSets are managed by Deployments rather than created directly.

StatefulSet "StatefulSet is used for stateful applications like MySQL, PostgreSQL, Kafka, and Elasticsearch. Each Pod gets a unique identity and its own persistent storage. Even after restarting, the Pod keeps the same name and storage."

DaemonSet "DaemonSet ensures one Pod runs on every worker node. If a new worker node is added, OpenShift automatically creates a Pod on that node. It is mainly used for logging, monitoring, and security

### Source page 6

agents."

ConfigMap A ConfigMap stores non-sensitive application configuration, such as an application URL, port number, or log level. Instead of storing configuration inside the container image, we keep it separate.

This makes configuration changes easier without rebuilding the image. Updates to mounted ConfigMap files may take time to appear; ConfigMaps consumed as environment variables require the Pod to be restarted to pick up changes.

Secret A Secret stores sensitive information such as passwords, API tokens, and certificates. Applications can consume these values without hard-coding them into application code. Base64 encoding is not encryption, so access to Secrets should be restricted using RBAC and encryption at rest should be configured where appropriate.

Job "Job is used for one-time tasks. It runs until the task completes successfully and then stops. It is commonly used for database migration, batch processing, or data import."

Horizontal Pod Autoscaler (HPA) The Horizontal Pod Autoscaler (HPA) automatically adjusts the number of Pod replicas based on observed CPU or memory utilization, or on custom metrics, when the required metrics APIs are available. When demand increases, it can add replicas; when demand decreases, it can scale them down.

Pod Disruption Budget (PDB) A Pod Disruption Budget helps maintain application availability during voluntary disruptions, such as node draining for planned maintenance. For example, if an application has three Pods and its PDB requires at least two to remain available, Kubernetes will limit voluntary disruption so that the requirement is respected. A PDB does not prevent involuntary failures.

Core Workload Resources Requests, Limits, LimitRange and ResourceQuota

**Visual references from the original document:**

![Original document page 5](assets/page-previews/page-05.png)

## 04 — Requests, Limits & Quotas

### Source page 7

Introduction "Now let's understand how OpenShift manages CPU and memory resources. I'll explain this using a simple apartment example."

"Imagine the OpenShift cluster is an apartment complex. A namespace is one apartment, Pods are the family members, and CPU and memory are like electricity and water."

"If there are no rules, one family may use all the electricity and water, and other families won't get enough resources. To avoid this problem, OpenShift provides Requests, Limits, LimitRange, and ResourceQuota."

Request A request is the amount of CPU or memory that Kubernetes uses for scheduling and resource accounting for a container.

For example, if I configure a CPU request of 500 millicores and a memory request of 512 MiB, the Scheduler uses those values when deciding which worker node has sufficient allocatable resources.

A request is not a physical reservation of CPU or memory.

The Scheduler uses the request values to decide which worker node has enough allocatable resources to run the Pod.

Limit "Limit defines the maximum CPU and memory a Pod can use."

For example, if a container exceeds its memory limit, it can be terminated with an OOMKilled reason.

CPU limits are enforced differently: the container is throttled rather than killed for exceeding its CPU limit.

So, a request is used for scheduling and resource accounting, while a limit sets the maximum amount of a resource a container can use.

LimitRange "LimitRange works at the namespace level. It defines the default, minimum, and maximum CPU and memory values for Pods."

Developers can choose different resource values for different Pods, but they must stay within the configured limits. If they don't specify resources, the defaults defined in the LimitRange are

**Visual references from the original document:**

![Original document page 7](assets/page-previews/page-07.png)

## 05 — RBAC in OpenShift

### Source page 8

automatically applied.

ResourceQuota "ResourceQuota also works at the namespace level. It limits the total resources that a namespace can consume."

"For example, we can limit the total CPU, memory, number of Pods, PVCs, ConfigMaps, and Secrets that a namespace can create."

"This prevents one project from consuming all the cluster resources."

"What is the difference between LimitRange and ResourceQuota?"

"LimitRange controls resources for each individual Pod, whereas ResourceQuota controls the total resources that all Pods in a namespace can consume."

RBAC in OpenShift

Introduction "Now I'm going to explain RBAC. RBAC stands for Role-Based Access Control. It is an authorization mechanism in OpenShift that controls who can perform what action on which resource."

"In simple words, RBAC decides who has permission to access cluster resources."

Role A Role is namespace-scoped. It defines the permissions a user has within a specific namespace.

For example, a developer may have permission to create, update, and delete Pods only in the dev namespace.

ClusterRole A ClusterRole is cluster-scoped. It defines permissions across the entire cluster. OpenShift provides built-in ClusterRoles such as cluster-admin, admin, edit, and view."

"So the main difference is: Role works only inside one namespace, whereas ClusterRole can be used across the cluster.

RoleBinding

## 06 — OpenShift Build Process

### Source page 9

RoleBinding assigns a Role or ClusterRole to a user, group, or service account within a specific namespace.

For example, if I assign the edit ClusterRole to the user Maximus through a RoleBinding in the dev namespace, Maximus can edit the resources covered by that role in the dev namespace.

ClusterRoleBinding ClusterRoleBinding also assigns a ClusterRole to a user, but the permission is applied across the entire cluster.

For example, if I assign the cluster-admin ClusterRole to Maximus using a ClusterRoleBinding, Maximus receives cluster-wide administrator permissions.

Easy Way to Remember An easy way to remember is:

Role and ClusterRole define what permissions a user has.

RoleBinding and ClusterRoleBinding define who gets those permissions and where.

OpenShift Build Process

Introduction "Now let's see how an application is built and deployed in OpenShift. I'll explain the complete flow from source code to a running application."

Dockerfile The first step is to create a Dockerfile. A Dockerfile contains instructions for building a container image.

"It defines the base image, installs required packages, copies the application files, sets environment variables, and defines how the application should start."

"Once the Dockerfile is ready, we can build the container image."

Build Image

### Source page 10

The image can be built using tools such as Podman or through a CI pipeline. After the image is created, it is pushed to a container registry such as Quay or Docker Hub.

Deploy in OpenShift After the image is available in the registry, we create an OpenShift project and deploy the application by referencing the image in the workload configuration.

What happens internally?

Internally, a Deployment manages a ReplicaSet, and the ReplicaSet creates and maintains the required Pods.

The Scheduler assigns the Pod to a worker node. Then CRI-O pulls the image from the registry if it is required by the image pull policy and is not already available locally. Finally, the container starts and the application can become available.

"This is the basic manual deployment process."

Continuous Integration (CI) "Now let's see how this process is automated using Continuous Integration, or CI."

"Whenever a developer commits code to Git, the CI pipeline is automatically triggered."

CI Flow "The pipeline compiles the code, runs unit tests, builds the container image, performs security scanning, and finally pushes the image to the container registry."

"Common CI tools are Tekton, Jenkins, and GitHub Actions."

Continuous Delivery / Deployment (CD) "After the image is built, the next step is Continuous Delivery or Continuous Deployment."

CD Flow When a new image is available in the registry, the CD tool or image automation must update the workload's image reference or trigger an image update. Simply pushing a new image to the registry does not automatically update a Deployment.

OpenShift performs a rolling update when the Deployment's Pod template changes. It creates new Pods using the updated image. As the new Pods become ready, the old Pods are scaled down according to the rollout strategy.

"This helps us deploy new versions with little or no downtime."

Common CD tools include Argo CD, Harness, and IBM UrbanCode Deploy.

Buildah & Image Pull Policy Why Buildah?

### Source page 11

Buildah is commonly used for building container images because it does not require the Docker daemon, supports rootless builds, and integrates well with CI pipelines such as Tekton.

Image Pull Policy "Image Pull Policy tells OpenShift when to pull the image from the registry."

"There are three options: "

Always – The kubelet contacts the registry whenever it starts a container to resolve the image reference. If the image digest is already present, cached layers can still be reused.

IfNotPresent – The kubelet pulls the image only if the referenced image is not already available locally.

Never – The kubelet uses only the locally available image and does not attempt to pull it from a registry.

In production, image tags and digests should be managed carefully. IfNotPresent can avoid unnecessary downloads, while Always can be useful when using mutable tags. For predictable deployments, immutable image tags or digests are recommended.

Simple Summary So, the complete flow is:

Developer writes the code → the Dockerfile defines how to build the image → the image is pushed to a registry → CI automates testing and image building → CD or GitOps updates the workload in OpenShift → OpenShift creates the Pods and makes the application available.

Introduction Now let's understand storage in OpenShift. By default, Pods are ephemeral, which means their local writable container filesystems are temporary.

Why do we need storage?

Suppose I have a MySQL Pod. It writes database files to its container filesystem. If the Pod is deleted or recreated, those files may be lost. This is not acceptable for a database, so we use persistent storage.

To solve this problem, we use Persistent Storage.

Persistent Storage Persistent storage keeps data outside the Pod's ephemeral container filesystem. When a replacement Pod is created, it can mount the same persistent volume, subject to the storage system and access-mode constraints.

OpenShift Storage Architecture

**Visual references from the original document:**

![Original document page 9](assets/page-previews/page-09.png)

## 07 — Persistent Storage

### Source page 11

Buildah is commonly used for building container images because it does not require the Docker daemon, supports rootless builds, and integrates well with CI pipelines such as Tekton.

Image Pull Policy "Image Pull Policy tells OpenShift when to pull the image from the registry."

"There are three options: "

Always – The kubelet contacts the registry whenever it starts a container to resolve the image reference. If the image digest is already present, cached layers can still be reused.

IfNotPresent – The kubelet pulls the image only if the referenced image is not already available locally.

Never – The kubelet uses only the locally available image and does not attempt to pull it from a registry.

In production, image tags and digests should be managed carefully. IfNotPresent can avoid unnecessary downloads, while Always can be useful when using mutable tags. For predictable deployments, immutable image tags or digests are recommended.

Simple Summary So, the complete flow is:

Developer writes the code → the Dockerfile defines how to build the image → the image is pushed to a registry → CI automates testing and image building → CD or GitOps updates the workload in OpenShift → OpenShift creates the Pods and makes the application available.

Introduction Now let's understand storage in OpenShift. By default, Pods are ephemeral, which means their local writable container filesystems are temporary.

Why do we need storage?

Suppose I have a MySQL Pod. It writes database files to its container filesystem. If the Pod is deleted or recreated, those files may be lost. This is not acceptable for a database, so we use persistent storage.

To solve this problem, we use Persistent Storage.

Persistent Storage Persistent storage keeps data outside the Pod's ephemeral container filesystem. When a replacement Pod is created, it can mount the same persistent volume, subject to the storage system and access-mode constraints.

OpenShift Storage Architecture

### Source page 12

Explain the flow This diagram shows the storage architecture in OpenShift.

"The application runs inside a Pod."

"The Pod requests storage using a Persistent Volume Claim, or PVC."

"The PVC gets storage from a Persistent Volume, or PV."

A StorageClass describes how storage should be dynamically provisioned. The CSI provisioner uses the StorageClass parameters to request a volume from the storage backend. Kubernetes then represents the provisioned volume as a PersistentVolume (PV).

A simplified flow is: Application → Pod → PVC → StorageClass and CSI provisioner → Storage Backend, with the provisioned storage represented by a PV and bound to the PVC.

StorageClass, PV and PVC StorageClass A StorageClass describes the provisioner and parameters used to create storage dynamically. It does not itself create the storage; the CSI provisioner or other configured provisioner performs that work.

CSI Driver The CSI Driver is responsible for connecting OpenShift with the storage backend. Whenever a Pod requests storage through a PVC, the CSI Driver communicates with the storage system, creates the required volume, attaches it to the worker node, and makes it available to the Pod.

Pod → PVC → StorageClass → CSI Driver → Storage Backend Persistent Volume (PV) A PersistentVolume (PV) is a Kubernetes resource that represents storage made available to the cluster. The actual data resides on the storage backend.

For example, a 100 GB volume provisioned from NetApp or AWS can be represented in OpenShift by a PersistentVolume.

Persistent Volume Claim (PVC) A PVC is simply a request for storage.

### Source page 13

For example, an application may request 20 GiB of storage with ReadWriteOnce access. Kubernetes binds the PVC to a matching available PV, or a dynamic provisioner creates a suitable volume if a StorageClass is specified.

Access Modes ReadWriteOnce (RWO) ReadWriteOnce means the volume can be mounted as read-write by a single node at a time.

Depending on the CSI driver and workload configuration, multiple Pods on that same node may be able to use the volume. ReadWriteOncePod is a separate access mode that restricts read-write mounting to a single Pod.

This is commonly used for databases like MySQL, PostgreSQL, and MongoDB.

ReadOnlyMany (ROX) ReadOnlyMany means the volume can be mounted as read-only by multiple nodes at the same time, if the storage driver supports it.

This is useful for static website content or shared configuration files.

ReadWriteMany (RWX) ReadWriteMany means the volume can be mounted as read-write by multiple nodes at the same time, if the storage driver supports it.

This is commonly used for shared file storage or applications that need shared data.

Volume Modes & Reclaim Policy Volume Modes Filesystem Filesystem mode presents the volume with a filesystem, such as ext4 or XFS, which is mounted for the container to use.

## 08 — OpenShift Networking

### Source page 14

Block Block mode gives the application access to a raw block device without a filesystem being created by Kubernetes. It is commonly used by applications that manage their own storage layout.

Reclaim Policy The reclaim policy determines what happens to a dynamically or statically provisioned PersistentVolume after its claim is released.

Delete With the Delete reclaim policy, deleting the PVC releases the PV. The provisioner may then delete the underlying storage asset, depending on the driver and storage configuration.

Retain (if you cover it later) With the Retain reclaim policy, the PV and underlying storage are preserved after the claim is released. An administrator must handle the retained volume before it can be reused.

OpenShift Networking From an application perspective, we can understand how traffic reaches our application.

At a high level, traffic can come from a user, pass through the OpenShift Router when the application is exposed using a Route, then reach a Service and finally the application Pods. Behind the scenes, the Pod network provides connectivity between Pods and nodes.

CNI CNI stands for Container Network Interface.

CNI stands for Container Network Interface. It defines a standard interface used by container runtimes and networking plugins to configure container networking.

When a Pod is created, the configured networking plugin provides its network connectivity and IP address.

You can think of CNI as the interface through which the networking plugin connects a Pod to the OpenShift network.

Give a small example

### Source page 15

For example, when I create a Pod, I do not manually assign an IP address to it.

The networking plugin configures the Pod's network connection and assigns an IP address that it can use to communicate with other Pods.

Important distinction And one important point — CNI is different from Service and Route.

CNI provides Pod networking. A Service provides a stable way to access a set of Pods. A Route exposes HTTP and HTTPS applications outside the cluster through the OpenShift Router.

OVN-Kubernetes In OpenShift 4.18, OVN-Kubernetes is the default network plugin.

OVN-Kubernetes uses Open Virtual Network (OVN) and Open vSwitch to provide cluster networking.

Each Pod receives its own IP address, and Pods can communicate across worker nodes through the cluster network, subject to network policies and other configuration.

We do not have to manually configure basic connectivity between Pods. OpenShift configures the cluster network for us.

Simple example For example, imagine Pod A is running on Worker 1 and Pod B is running on Worker 2.

Pod A can communicate with Pod B over the cluster network, provided that network policies and other controls allow the traffic.

Then point to the Geneve/overlay concept The communication between nodes uses an overlay network. We don't need to go deep into that today. The main thing to remember is that OpenShift provides this network connectivity for us.

OVN-Kubernetes uses a Geneve-based overlay and Open vSwitch on the nodes. It also supports features such as NetworkPolicy.

### Source page 16

OpenShift Services Next is the Service. Pod IP addresses are temporary. If a Pod is recreated, its IP address can change.

We do not want applications to depend directly on individual Pod IP addresses. A Service provides a stable endpoint and forwards traffic to its selected backend Pods.

Simple example For example, let's say I have three application Pods.

Instead of connecting directly to Pod 1, Pod 2, or Pod 3, the middleware application connects to the Service.

The Service forwards traffic to an available backend Pod.

Services commonly use selectors to identify backend Pods by matching their labels.

ClusterIP is used for internal cluster communication. For example, a frontend Pod can connect to a backend Service by using its DNS name instead of an individual Pod IP address.

ClusterIP is mainly for internal communication. For example, my frontend Pod needs to communicate with my backend Service. The frontend can use the Service name instead of the individual Pod IP.

NodePort NodePort exposes a Service on a port allocated from the configured NodePort range on each node.

A client that can reach a node IP and that port can access the Service. Actual external reachability depends on routing, firewall rules, and cluster network configuration.ahttps:

//myapp.company.comhttp: //192.168.10.20:

LoadBalancer LoadBalancer is used when we want an external load balancer in front of a Service. In a cloud environment, the cloud provider may provision the load balancer. On bare metal, a solution such as MetalLB can provide this functionality when installed and configured.

ahttps://myapp.company.comhttp://192.168.10.20:32080

**Visual references from the original document:**

![Original document page 14](assets/page-previews/page-14.png)

![Original document page 15](assets/page-previews/page-15.png)

## 09 — Routes, TLS & NetworkPolicy

### Source page 17

In a cloud environment, the cloud provider can provide the load balancer. On bare metal, we can use something like MetalLB if configured.”

OpenShift Routes Now let's talk about Routes.

Route is mainly used when we want to expose an application outside the OpenShift cluster using HTTP or HTTPS.

The OpenShift Router receives the request, uses the Route configuration to identify the target Service, and forwards the traffic to that Service. The Service then directs traffic to one of the application Pods.

So the flow is basically:

Simple real-world example For example, imagine our application is called orders.

A user accesses something like orders.example.com.

The request reaches the OpenShift Router. The Route configuration tells the router which Service is associated with that hostname, and the Service forwards the traffic to the application Pods.

Route TLS types There are three common TLS options here.

Edge:

### Source page 18

With Edge termination, TLS ends at the OpenShift Router. The connection from the client to the Router uses HTTPS. The Router decrypts the request and typically forwards it to the backend over HTTP.

Passthrough With Passthrough termination, the Router does not decrypt the traffic. The encrypted TLS connection passes through to the application Pod, where TLS is terminated.

Re-encrypt With Re-encrypt termination, TLS ends at the Router, and the Router establishes a separate TLS connection to the backend.

Summary So the easy way to remember it is:

Edge – TLS is terminated at the Router. Passthrough – TLS remains encrypted through the Router and is terminated at the application. Re-encrypt – TLS is terminated at the Router, then a new TLS connection is established to the backend.

NetworkPolicy

### Source page 19

A NetworkPolicy controls which Pods can communicate with which other Pods and, depending on the policy, which traffic is allowed into or out of selected Pods.

If no NetworkPolicy selects a Pod for a particular traffic direction, that direction is generally allowed by default, subject to the cluster network configuration.

When a NetworkPolicy selects a Pod for ingress or egress isolation, only traffic allowed by the applicable policies is permitted for that direction. Multiple NetworkPolicies are additive: their allowed traffic is combined.

Example For example, imagine we have three layers: frontend, backend, and database.

We can create a NetworkPolicy that allows the backend Pods to communicate with the database Pods while preventing other Pods from accessing the database, subject to the policy selectors and any other applicable policies.

Explain ingress and egress simply Ingress means traffic coming into the selected Pods.

Egress means traffic going out from the selected Pods.

Then:

You can think of NetworkPolicy as a firewall-like control for Pod traffic within the cluster.

OpenShift 4.18 supports NetworkPolicy with OVN-Kubernetes, including ingress and egress controls.

**Visual references from the original document:**

![Original document page 17](assets/page-previews/page-17.png)

![Original document page 18](assets/page-previews/page-18.png)

![Original document page 19](assets/page-previews/page-19.png)

