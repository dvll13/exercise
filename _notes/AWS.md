### AWS services:

- Compute
- Generative AI
- Database and Storage
- Content delivery
- Specialized services

Client -> Request -> Server validation -> Response

## ++Cloud computing++

This is the **on-demand delivery of IT resources** (servers, storage solutions, databases, networking components, artificial intelligence and machine learning (AI/ML) tools, and more) over the Internet **with flexible pay-as-you-go pricing**. Customers can use these resources to **build, deploy, and manage applications and services through the cloud infrastructure**, rather than maintaining local hardware or software.

### Cloud deployment types

- **cloud** - move or create resources in the Cloud;
- **on-premises** - it is sometimes sought for its ability to provide dedicated resources and low latency; it's the same as legacy IT infrastructure while using application management and virtualization technologies to try increasing resource utilization, but doesn't provide some of the Cloud benefits;
- **hybrid** - in a hybrid deployment, cloud-based resources and on-premises infrastructure work together. This approach is ideal for situations where legacy applications must remain on premises due to maintenance preferences, sensitive data or regulatory requirements. Multi-cloud deployments can also be considered hybrid deployments.

### Benefits of the AWS Cloud

- **flexible pay-as-you-go** - you can use build-in budgeting tools to find ways to save money each month
- massive **economies on scale** - large worldwide infrastructure available at lower cost to the clients
- **stop guessing capacity** - you could buy less or more infrastructure that's needed throughout the years (dynamically scale)
- increase **speed and agility** - you can provision and deprovision resources when needed (e.g. for quickly responding to new market needs, trying things, etc.)
- **stop spending money and time** on running and providing own **data centers**
- **go global** in minutes - we can also choose in which **region/s** to deploy our apps

## ++Introduction to AWS Global Infrastructure++

**Hight availability and Fault tolerance (multiple layers failure handling)** - multiple groups of datacenters make sure the apps stay accessible with minimal downtime

**AWS Regions** are physical locations around the world that contain groups of data centers. These groups of data centers are called **Availability Zones (AZs)**. Each AWS Region consists of a minimum of 3 physically separate Availability Zones within a geographic area. If one region fails, another covers.

An **Availability Zone** consists of **one or more data centers**, each with redundant power, networking, and connectivity, and housed in separate facilities. Regions and Availability Zones are designed to provide low-latency, fault-tolerant access to services for users within a given area.

It's recommended to **distribute your resources across multiple AZs**. That way, if one AZ encounters an outage, your business applications will continue to operate without interruption. With this approach of redundancy and resource isolation, AWS customers can achieve the **benefits of high availability and fault tolerance**.

You should choose locations **closer to your clients** for lower latencies.

### The AWS Shared Responsibility Model

**Customers are responsible** for managing security requirements for their data and client-side encryption.

Depending on the service used, **responsibilities might shift between the customer and AWS**. Components such as server-side encryption, network traffic protection, platform and application management, and OS, network, and firewall configuration vary by service in terms of who is responsible for these items.

**AWS is responsible** for protecting the infrastructure that runs all of the services offered in the AWS Cloud.

## ++Computing - Amazon Elastic Compute Cloud (Amazon EC2)++

Essentially, _compute in the cloud_ means creating virtual machines with a cloud provider to run applications and tasks over the internet. This is an **unmanaged service**, meaning that you have full control over virtual machines and the patching, scaling and managing the OS, while AWS manages the underlying infrastructure and **just provides raw compute resources**.

**EC2** instances are Virtual Machines (**VMs**). They are isolated from each other and share an underlying **host machine** (and its resources) with multiple other instances, which is a concept called **multi-tennancy**.

The job of **resource sharing and isolation** is being done by a piece of software called **hypervisor**, which is running on the host machine.

Vertically scaling instance - you can give an instance more memory or cpu.

You can **launch and stop** instances and **pay only for their compute tim**e when running.

When **launching an EC2 instance**, you start by selecting an **Amazon Machine Image (AMI)** template, which defines the operating system and might include additional software. You also choose an **instance type**, which determines the underlying hardware resources, such as CPU, memory, and network performance.

You can **connect to an EC2 instance** in various ways (SSH, RDP, AWS Systems Manager, etc.) and then manage it.

**Instance types** are grouped in **Instance Families**, which offer various combinations of resources. IFs are:

- **General purpose** - balanced resources (for diverse workloads, web servers, code repos, or when you are not sure how workload will perform ahead of time)
- **Compute optimized** - compute intensive tasks (gaming servers, high-performance computing (HPC), ML and scientific modeling)
- **Memory optimized** - memory intensive tasks (e.g. fast performance for workloads that process large data sets in memory)
- **Accelerated computing** - floating point calculations, graphics processing, data pattern matching. They use hardware accelerators (co-processors like GPUs that perform functions more efficiently than SW run on CPUs)
- **Storage optimized** - high performance for locally stored data, such as large databases, data warehousing, and I/O-intensive applications.

After chosing the Instance Type, then we should **choose the Instance Size** (or resources, which reflects price).

We can **change the types** whenever we want.

## ++How to Provision AWS Resources++

**Instance managment** is done by using **API Requests**.

There are 3 ways of **interacting with AWS Services**:

- **AWS Management Console** (browser based)
- **AWS CLI** - makes automation through scripting possible
- **AWS SDK** - interact with AWS through various programming languages (e.g. C++, Java, and .NET)

### Amazon Machine Images (AMIs)

An AMI is a template that **includes the operating system, storage setup, architecture type, permissions for launching, and any extra software that is already installed**. You can use one AMI to **launch several EC2 instances** that all have the same setup.

_AMIs can be used in **three ways**:_

- **create your own** by building a custom AMI with specific configurations and software tailored to your needs.
- use **pre-configured AWS AMIs**, which are set up for common operating systems and software.
- **purchase AMIs from the AWS Marketplace**, where third-party vendors offer specialized software designed for specific use cases.

### ++AWS pricing options++

**Capacity Reservations** - with Amazon EC2 Capacity Reservations, you **reserve compute capacity** in a specific Availability Zone for critical workloads. Reservations are charged at the **On-Demand rate**, whether used or not. You only pay for the instances you run. This is ideal for _strict capacity requirements_ for current or _future business-critical workloads_.

- **On-Demand Instances -** pay **only for the compute capacity** you consume with no upfront payments or long-term commitments required. The customer can test and adjust based on actual usage before committing to longer-term options
- **Reserved Instances -** get a savings of up to 75 percent over On-Demand pricing by applying discounts across instance sizes and multiple Availability Zones within a Region, committing to a **1-year or 3-year term** for _steady-state,_ _predictable workloads_ using specific instance families and AWS Regions. When you purchase a Reserved Instance, AWS automatically applies the discount to other instance sizes within the same family based on the instance size footprint. It also applies the discount across multiple Availability Zones for enhanced resource distribution and fault tolerance
- **Spot Instances -** bid on spare compute capacity at up to **90 percent off the On-Demand price**, with the flexibility to be **interrupted** when AWS reclaims the instance (e.g. batch processing workload that can tolerate occasional interruptions)
- **Savings Plans - s**ave up to 72 percent across a variety of instance types and services by committing to a **consistent usage level for 1 or 3 years** (commitment to use a specified amount of compute power (measured per hour)). Payment options include All upfront, Partial upfront, or No upfront. Good for _critical workloads that need consistent capacity and predictable pricing_
- **Dedicated Hosts - r**eserve an **entire physical server for your exclusive use**. This option offers full control over instances placement and resource allocation and is ideal for workloads with _strict security or licensing needs_
- **Dedicated Instances** - pay for **instances running on hardware dedicated solely to your account**. This option provides isolation from other AWS customers

## ++Scaling Amazon EC2++

If you've ever tried to access a **website that wouldn't load** and kept timing out, it might have been **overwhelmed** by more requests than it could handle.

**Scalability** is about a system’s potential to grow over time by adding **resources** (scale up) or more **machines** working in parallel (scale out). Scalability focuses on **long-term capacity planning** to make sure that the system can grow and accommodate more users or workloads as needed.

**Elasticity** is the ability to automatically scale resources up or down in response to real-time demand. Elasticity provides cost efficiency and optimal resource usage **at any given moment**.

### **Amazon EC2 Auto Scaling**

Amazon EC2 Auto Scaling **automatically adjusts the number of EC2 instances** based on changes in application demand, providing better availability. It offers two approaches. **Dynamic scaling** adjusts in real time to fluctuations in demand. **Predictive scaling** preemptively schedules the right number of instances based on anticipated demand.

You can create **Auto Scaling groups**, which are collections of EC2 instances that can scale in or out to meet your application’s needs. They are configured with the following three _key settings_: **Minimum Capacity** (starts with it)**, Desired Capacity** (defaults to your minimum capacity)**, Maximum Capacity**.

EC2 Auto Scaling uses EC2 instances, you **pay for only the instances you use**, when you use them. This gives you a cost-effective architecture that provides the best customer experience while reducing expenses.

EC2 Auto Scaling to work **requires some other AWS services** to make it all happen (to collect different metrics). **Amazon CloudWatch** would be used for that.

## ++Directing Traffic with Elastic Load Balancing (ELB)++

Spreading workloads **improves the performance** of your applications by preventing any single resource from having to handle the full workload on its own.

**Elastic Load Balancing** automatically **distributes** incoming application traffic across multiple resources, such as EC2 instances, to optimize performance and reliability. A load balancer serves as the **single point of contact** for all incoming web traffic to an Auto Scaling group. As the number of EC2 instances fluctuates in response to traffic demands, incoming requests are first directed to the load balancer. From there, the traffic is distributed evenly across the available instances. ELB scales elastically. This means it adjusts traffic routing based on demand **without increasing hourly costs**, which is a key benefit.

Although ELB (redistributes workload) and Amazon EC2 Auto Scaling (scales instances) are **distinct services**, they work in **tandem** to enhance application performance and ensure high availability.

**ELB benefits:**

- **Efficient traffic distribution -** ELB evenly distributes traffic across EC2 instances, preventing overload on any single instance and optimizing resource utilization
- **Automatic scaling -** ELB scales with traffic and automatically adjusts to changes in demand for a seamless operation as backend instances are added or removed
- **Simplified management -** ELB decouples front-end and backend tiers and reduces manual synchronization. It also handles maintenance, updates, and failover to ease operational overhead

### **Routing methods**

To optimize traffic distribution, ELB uses several routing methods:

- **Round Robin -** distributes traffic evenly across all available servers in a cyclic manner
- **Least Connections** - routes traffic to the server with the fewest active connections, maintaining a balanced load
- **IP Hash** - uses the client’s IP address to consistently route traffic to the same server
- **Least Response Time** - directs traffic to the server with the fastest response time, minimizing latency

## ++Messaging and Queuing (SQS, SNS, EB)++

Tightgly coupled architecture (Single monolithic service) - when a component/app fails the whole system fails.

Loosely coupled architecture (Microservices) - we have a buffer (for messaging an queueing) between the apps. Messages remain in the buffer until they are eventually processed.

AWS uses a **loosely coupled architecture** and the services responsible for the effective communication between the different parts of the app are **Amazon EventBridge**, **Amazon Simple Queue Service (SQS)** and **Amazon Simple Notification Service (SNS)**. These services support building event-driven and message-based systems.

**SQS** - **send, store and receive messages** between SW components of any scale, making sure **messages are not lost** and that other services don't need to be available for processing. In Amazon SQS, an application places messages into a **queue**, and a user or service retrieves the message, processes it, and then removes it from the queue.

**SNS** - sends messages to services too, but unlike SQS it **needs a response now**. It can be used to fan out notifications to end users like _emails, mobile push and SMS_. It is a publish-subscribe service that publishers use to send messages to subscribers through SNS topics. The **subscribers** can include web servers, email addresses, Lambda functions, and various other endpoints. Amazon SNS makes sure that these notifications are promptly delivered to the **right audience**, improving the efficiency and relevance of the communication.

**EventBridge** - serverless service that helps connect different parts of an application using **events**, helping to build scalable, event-driven systems. With EventBridge, you **route events** from sources like custom apps, AWS services, and third-party software to other applications. EventBridge simplifies the process of _receiving, filtering, transforming, and delivering events_

## ++Introduction to Serverless Computing++

With **unmanaged services** (like Amazon EC2) - you set up and manage everything: the operating system, security updates, and network settings. AWS only takes care of the physical hardware.

**Managed services (serverless)** (e.g. SQS, SNS, ELB) shift more operational responsibilities to AWS, so you can save time and focus on building the app and less on managing infrastructure. You don't see and manage the underlying infrastructure or instances. You **still need to set up** things like _deployment options, scaling, and environment settings_

**Fully-managed services** (AWS Lambda) - like serverless ones — take abstraction even further, eliminating the need to provision or manage any servers at all. The underlying infrastructure is fully managed by AWS, so you can focus entirely on writing and deploying code. You upload your code, and AWS takes care of the rest, including infrastructure, scaling, and availability.

## ++AWS Lambda++

Lambda is a **serverless compute service** that runs code **in response to events** without the need to provision or manage servers. It **automatically manages** the underlying infrastructure, scaling resources based on the volume of requests. You are **charged only for the compute** time consumed, down to the millisecond. You can optimize performance by configuring the appropriate memory size for your function.

Lambda is ideal for building **responsive, quick, event-driven applications** across a wide range of industries. Examples: handling website requests, processing batches of data and generating expense reports. _Real-time image processing for a social media application, Personalized content delivery for a news aggregator, Real-time event handling for an online game._

Usage (create a **Lambda function (LF)**, put your **code** in there, configure a **trigger** and your fn **runs** in response to that trigger. no matter howe many triggers we have, LF will scale and take care of patching, updates and security):

- First, **upload** the code to Lambda, which uploads as a _LF_
- Next, **configure your code** to be triggered by events, like AWS services, mobile apps, or HTTP requests
- Your code **runs only when an event occurs**, like a file upload or user action. Lambda automatically handles all the server management, scaling, and infrastructure. The Lambda **runtime** executes your function code using the event data passed to it
- You are **charged** only for the compute time consumed, down to the millisecond. The price depends on the amount of memory that you allocate to your function

**Max duration** of a LF is 15 min.

Lambda **supports different languages** like Java, Python Node.js.

Lambda **easilly integrates** with other AWS services.

The key components of AWS Lambda are the **function**, **triggers**, and **runtimes**. These components handle code, respond to events, and provide the language environment. Customers do not need to manage servers, scaling, or operating systems. AWS takes care of all that.

## ++Containers and Orchestration on AWS++

**Containers** provide a reliable way to **package** your environment (application’s code, runtime, configuration and dependencies) into a **single portable unit**, making them ideal for workflows that require high security, reliability, speed, and scalability. This makes convenient to deploy and scale our apps anywhere. They are **faster and lighter that VMs**, because they share the host's OS.

**Container orchestration services (ECS and EKS)** manage the lifecycles of containers, including starting, stopping, running them across a cluster, handling recoveries from failure, monitoring, updates and automating deployment. They also scale them in/out when required.

- **Amazon Elastic Container Service (Amazon ECS) -** if we want something **streamlined and integrated**, but we still want to **define** app's images and resources (EC2 instance types, load balancers). ECS auto manages the containers and their infra based on those settings. It is a **scalable** container orchestration service for running and managing containers on AWS, like Docker containers. Docker is a software platform for building, testing, and deploying applications quickly. _**Launch types:**_
  - _**Amazon ECS with Amazon EC2**_ _is ideal for **small-to-medium businesses** that need **full control over infrastructure**. Suitable for custom applications requiring specific hardware or networking configurations, with the flexibility of Amazon EC2 and the simplicity of Amazon ECS_
  - **Amazon ECS with AWS Fargate** is perfect for **startups or small teams** building web applications with **variable traffic**. It's a **serverless** option—no server management required—so teams can focus on development while Amazon ECS handles scaling and orchestration
- **Amazon Elastic Kubernetes Service (Amazon EKS)** - **fully mangaged** service. Kubernetes is a **more complex Open source** platform that **automates and simplifies** containerized apps **deployment, scaling and management**. EKS also makes it convenient running Kubernetes clusters in AWS. It allows **more control and flexibility**. **Launch types**:
  - _**Amazon ECS with Amazon EC2** is best for **enterprises needing full control** over infrastructure. It offers deep customization of EC2 instances alongside Kubernetes scalability—ideal for complex, large-scale workloads_
  - _**Amazon ECS with AWS Fargate** is great for teams wanting Kubernetes **flexibility without managing servers**. It combines Kubernetes power with **serverless** simplicity, helping to scale applications quickly across various use cases_

**Amazon Elastic Container Registry (Amazon ECR)**

This is a **fully managed** container registry where you can _store, manage, and deploy_ container images. You can push, pull, and manage images in your Amazon ECR repositories using standard container tooling and CLIs.

Where our container actually run:

- **Amazon EC2 (Elastic Compute Cloud)** - we have full control, but **we have to manage the underlying structure**
- **Fargate** - **severless** compute engine for containers (or container hosting platform). AWS manages the servers and **we manage our container**

**Workflow:**

1. Start with **uploading** a container image to ECS
2. Choose **orchestration** service (ECS or EKS)
3. Select which **compute platform** will run the container (ECS or Fargate)

#### **When to use what?**

**Amazon ECS** is a scalable service for orchestrating containers on AWS, whereas **Amazon EKS** helps simplify Kubernetes deployment. **Amazon ECR** stores and manages OCI-compliant container images, integrating with **Amazon ECS, Amazon EKS, and Fargate**. **Fargate** is a serverless compute engine for containers, removing the need to manage infrastructure and working with **Amazon ECS and Amazon EKS**.

## ++Additional Compute Services++

**Elastic Beanstalk** _—_ a **fully managed** service that **streamlines the deployment, management, and scaling of web applications**. Developers can upload their code, and Elastic Beanstalk **automatically handles the provisioning of infrastructure, scaling, load balancing, and application health monitoring**. It supports various programming languages and frameworks, such as Java, .NET, Python, Node.js, Docker, and more. It provides full control over the underlying AWS resources while automating many operational tasks. We can save and later deploy configurations. We still have visibility and control of the underlying resources.

**Good for:** Deploying and managing web applications, RESTful APIs, mobile backend services, and microservices architectures, with automated scaling and simplified infrastructure management

**AWS Batch** _—_ a **fully managed** compute service that you can use to run **heavy-duty tasks** like processing massive datasets, running simulations, or performing complex calculations. It **automatically schedules, manages, and scales** compute resources for batch jobs, optimizing resource allocation based on job requirements.

**Good for:** Processing large-scale, parallel workloads in areas like scientific computing, financial risk analysis, media transcoding, big data processing, machine learning training, and genomics research

**Lightsail** _—_ cloud service that **simplifies web app hosting** by offering virtual private servers (VPSs), storage & compute, databases, and networking at a predictable **cost-effective** monthly price. It’s ideal for small businesses, basic workloads, and developers seeking a straightforward AWS experience without the complexity of the full AWS Management Console. Uses a managed infra, it's easy to manage and takes care of a lot of the complexity that comes with traditional web app hosting.

**Good for:** Basic web applications, low-traffic websites, development and testing environments, small business websites, blogs, and learning cloud services

**Outposts** _—_ **fully managed hybrid cloud solution** that extends AWS infrastructure and services to on-premises data centers. It provides a consistent experience between on premises and the AWS Cloud, offering compute, storage, and networking components. We can run AWS services locally, by still benefiting from Cloud Computing.

**Good for:** Low-latency applications, data processing in remote locations, migrating and modernizing legacy applications, and meeting regulatory compliance or data residency requirements

#### When to use what?

**AWS Elastic Beanstalk** is a managed service for deploying and scaling web applications. **AWS Batch** runs large-scale batch computing workloads. **Amazon Lightsail** offers simplified VPS, storage, and networking. **AWS Outposts** extends AWS services to on-premises environments.

# ++Introduction to Going Global++

## ++Choosing AWS Regions++

Each region is **isolated** from the other regions (no data is transferred between them _without an explicit permission_)_._

Points to take into consideration:

#### **1. Compliance**

It's an important consideration when selecting Regions for deploying business resources. Different geographical locations have varying **regulatory requirements** and **data protection laws** that organizations must follow.

#### **2. Proximity**

When selecting a Region, you also want to consider how to achieve **low latency** for your users. Regions **closer to your user** base minimize data travel time, which reduces latency and enhances application responsiveness.

#### **3. Feature availability**

You also want to consider which specific features and services are available in each Region. AWS is constantly expanding features and services to multiple locations, but **not all Regions contain all AWS offerings**.

#### **4. Pricing**

When selecting a Region, pricing is also a factor that can influence your decision. **Some Regions have lower operational costs than others.**

**Building redundant architectures** - when your infrastructure has an interruption, you can switch to a redundant or backup infra (e.g. automatically picking from multiple previously configured AZs/Regions). This leads to quicker disaster recovery, improved business continuity, lower latency and compliance. In addition to deploying to multiple Regions, you also want to deploy resources to multiple Availability Zones. By building redundant architectures or replicating your resources across **multiple levels of AWS infrastructure**, you can improve application reliability.

### **Edge locations**

In addition to AWS Regions that contain Availability Zones, AWS has a **Global Edge Network** that provides **quicker cached content access** to users outside of standard Regions. These edge locations are strategically placed in areas like Atlanta, Georgia, USA or Shanghai, China to provide **low-latency access to AWS services and content delivery**. They are considered a vital part of the AWS content delivery network (CDN) and use services like CloudFront to efficiently distribute data to end users. They also host other services like **Amazon Route 53 (DNS)** which _routes users to internet apps_ (translate url to ip address), and **AWS Global Accelerator**. Also **Outposts** are used, allowing us to run _AWS services on-premises_.

**Amazon CloudFront** - Contend Delivery Network, designed to serve content as close to the users as possible (images, data, videos, apps, API, etc.). They are separate from Regions and are **designed to accelerate content delivery**.

#### To summarize:

**Regions** are physical locations around the world that contain multiple data centers. **Each Region contains at least three Availability Zones** (independent zone with its own power, networking, and connectivity). Each **Availability Zone** contains one or more data centers. **Edge locations** are devices in areas **outside of Regions**. These devices provide user access to frequently accessed (cached) data with **low latency**.

## ++Infrastructure and Automation++

**Infrastructure as Code (IaC)** - you can use it to **define your infrastructure in a file**, like a blueprint for your AWS architecture. Then you can use tools or services to **automatically build or configure your resource**s based on those blueprint specs. You can deploy the same setup multiple times and also track infra changes with source control.

### CloudFormation

A **IaC service** that helps you **model and set up your AWS resources** so that you can spend less time managing those resources and more time focusing on your applications that run in AWS. You create a **template** that describes all the AWS resources that you want (like Amazon Elastic Compute Cloud (EC2) instances), and **CloudFormation takes care of provisioning and configuring those resources for you**. It is designed to handle **complex infrastructure setups**. It defines IaC to help make sure that deployments are **consistent** across different environments such as **development, testing, and production**.

### Interacting with AWS resources

To interact with AWS resources, you must invoke **AWS APIs**. To interact with these APIs, you can use the **AWS SDKs**, the AWS Command Line Interface (**AWS CLI**), the **AWS Management Console**, or **IaC tools** such as CloudFormation.

#### 1: Programmatic access

Programmatic access includes options like the AWS CLI and AWS SDKs. These options are best suited for developers and those familiar with coding languages.

With the **AWS CLI**, you manage multiple AWS services directly from the command line. You can **automate** tasks through scripts. _For example, you might write a script to provide routine backups for a service such as Amazon Elastic Block Store (Amazon EBS)._

**AWS SDKs** can help integrate AWS services into your applications by providing APIs for various programming languages. AWS provides documentation and sample code to help you get started with using SDKs. You can invoke APIs for one part of an application process. _For example, you might use an SDK to store user data in an AWS storage service such as Amazon Simple Storage Service (Amazon S3)._

## ++Introduction to Networking++

**Amazon Virtual Private Cloud (VPC)**

tbd
