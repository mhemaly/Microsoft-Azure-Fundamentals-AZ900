# AZ-900 Microsoft Azure Fundamentals  
_Simplified & Structured Student Cheat Sheet_

---

## 1. Cloud Computing

Service delivery model over the internet (cloud). This includes but is not limited to:

- **Compute power**: servers (Windows, Linux), hosting environments, etc.  
- **Storage**: files and/or databases  
- **Networking**: in Azure and when connecting to your company network  
- **Analytics**: services for visualization and telemetry data  

### 1.1 Key Concepts

- **Scalability**: allocate and deallocate resources at any time  
- **Elasticity**: scale resources dynamically  
- **Agility**: react and deploy quickly  
- **Fault tolerance**: maintain uptime during component failures  
- **Disaster recovery**: recover from natural or human-induced disasters  
- **High availability**: agreed level of operational uptime  

\[
\text{Availability} = \frac{\text{uptime}}{\text{uptime} + \text{downtime}}
\]

---

## 2. Economies of Scale

As companies grow, they become more efficient at managing shared operations (HR, accounting, infrastructure, contracts, etc.).  
This efficiency reduces the **price per unit** of services, allowing big providers like Microsoft to offer lower prices and even some free services.

---

## 3. CapEx vs OpEx

Differences between Capital Expenditure (CapEx) and Operational Expenditure (OpEx):

|                   | Capital Expenditure | Operational Expenditure |
| :---------------- | :------------------ | :---------------------- |
| Up front cost     | Significant         | None                    |
| Ongoing cost      | Low                 | Based on usage          |
| Tax Deduction     | Over time           | Same year               |
| Early Termination | No                  | Anytime                 |
| Maintenance       | Significant         | Low                     |
| Value over time   | Lowers              | No change               |

---

## 4. Consumption-Based Pricing Model

The consumption-based model is a **pricing model** used in the cloud so that customers are charged **based on resource usage** only.

Key characteristics:

- No associated **upfront cost**  
- No **wasted resources** (no charges for unused resources)  
  - Blob storage that stores data is considered used (storage space consumed)  
  - Running VMs consume CPU, memory, etc. even with no traffic  
- **Pay for what you need**  
- **Stop paying when you don’t**  

**Consumption** is a virtual metric used to calculate how much each service in Azure was used.  
Each service has multiple detailed metrics to offer the best possible pricing.

---

## 5. Service Models & Responsibilities

### 5.1 Layers

**“As a Service”** means which party manages a particular layer and all layers below it.

- **Software layer**: application code and application data  
- **Platform layer**: OS and supporting software required to host the app  
- **Infrastructure layer**: hardware, networking, and virtualization to host the platform  

Mapping of technical layers:

| Layer            | Category       |
| :--------------- | :------------- |
| Application      | Software       |
| Data             | Software       |
| Runtime          | Platform       |
| Middleware       | Platform       |
| Operating System | Platform       |
| Virtualization   | Infrastructure |
| Servers          | Infrastructure |
| Networking       | Infrastructure |
| Storage          | Infrastructure |

### 5.2 Responsibility Matrix (On-Prem vs IaaS vs PaaS vs SaaS)



<!-- | Layer            | On-Premises | IaaS           | PaaS           | SaaS           |
| :--------------- | :---------- | :------------- | :------------- | :------------- |
| Application      | You         | You            | You            | Cloud provider |
| Data             | You         | You            | You            | Cloud provider |
| Runtime          | You         | You            | Cloud provider | Cloud provider |
| Middleware       | You         | You            | Cloud provider | Cloud provider |
| Operating System | You         | You            | Cloud provider | Cloud provider |
| Virtualization   | You         | Cloud provider | Cloud provider | Cloud provider |
| Servers          | You         | Cloud provider | Cloud provider | Cloud provider |
| Networking       | You         | Cloud provider | Cloud provider | Cloud provider |
| Storage          | You         | Cloud provider | Cloud provider | Cloud provider | -->


![Alt text](Responsibility_Matrix__IaaS_vs_PaaS_vs_SaaS.png "Optional title")

> **Student visual tip**  
> Imagine a vertical stack: **App & Data** at the top, **Hardware** at the bottom.  
> - On-prem: **you** manage all blocks.  
> - IaaS: provider manages the **bottom** (hardware & virtualization).  
> - PaaS: provider manages everything **except** your app & data.  
> - SaaS: provider manages **everything**; you only **use** the app.




---

## 6. Cloud Deployment Models

**Cloud deployment model** describes where company resources are deployed (public cloud, private datacenter, or both).

### 6.1 High-Level Deployment Comparison

| Model     | Cloud Provider | Own Datacenter |
| :-------- | :------------- | :------------- |
| Public    | ✅             | ✖              |
| Hybrid    | ✅             | ✅              |
| Private   | ✖             | ✅              |

### 6.2 Public Cloud

| Cloud Provider | Own Datacenter |
| :------------- | :------------- |
| ✅             | ✖              |

**Key characteristics**

- Everything runs on cloud provider hardware  
- No local hardware  
- Some services share hardware with other customers  

**Advantages**

- No CapEx (no initial investment)  
- High availability  
- Agility  
- Pay-as-you-go (PAYG) pricing  
- No hardware maintenance  
- No deep technical skills required  

**Disadvantages**

- Not all security and compliance policies can be met  
- No ownership over physical infrastructure  
- Some specific scenarios cannot be done  

### 6.3 Private Cloud

| Cloud Provider | Own Datacenter |
| :------------- | :------------- |
| ✖             | ✅              |

**Key characteristics**

- Everything runs in your own datacenter  
- Self-service should be provided  
- You maintain the hardware  

**Advantages**

- Can support any scenario  
- Total control over security and infrastructure  
- Can meet strict security and compliance policies  

**Disadvantages**

- Initial investment required (CapEx)  
- Agility limited by capacity and team skills  
- Very dependent on IT skills and expertise  

### 6.4 Hybrid Cloud

| Cloud Provider | Own Datacenter |
| :------------- | :------------- |
| ✅             | ✅              |

**Key characteristics**

- Combines both public and private cloud  

**Advantages**

- Great flexibility  
- Can run legacy apps in private cloud  
- Can reuse existing infrastructure  
- Can meet strict compliance requirements  
- Can leverage public cloud benefits  

**Disadvantages**

- Can be more expensive  
- More complex to manage  
- Requires strong, broad IT skills  

---

## 7. Azure Global Infrastructure

### 7.1 Data Center

- Physical facility  
- Hosts groups of networked servers  
- Own power, cooling, and networking  

### 7.2 Region

- Geographical area on the planet  
- One or more datacenters connected via low-latency network (< 2 ms)  
- Location for your services  
- Some services are available only in specific regions  
- Some services are global (not region-bound)  
- 50+ regions globally, plus special government and partner regions  

### 7.3 Availability Zone

- **Regional feature**  
- Group of **physically separate** facilities within a region  
- Designed to protect from datacenter failures  
- If one zone goes down, others keep running  

Two service categories:

- **Zonal** services (VMs, disks, etc.)  
- **Zone-redundant** services (SQL, Storage, etc.)  

Notes:

- Not all regions support availability zones  
- Supported regions have **three or more** zones  
- A zone = one or more datacenters  

### 7.4 Region Pair

- Each region is **paired** with another region in the same geography  
- Region pairs are **static** and cannot be chosen  
- Physical isolation (usually at least 300 miles apart when possible)  
- Some services replicate data automatically across pairs  
- Planned updates happen across region pairs  
- Supports data residency for disaster recovery  

Example region pairs:

| Region Pair A          | Region Pair B              |
| :--------------------- | :------------------------- |
| East US                | West US                    |
| UK West                | UK South                   |
| North Europe (Ireland) | West Europe (Netherlands)  |
| East Asia (Hong Kong)  | Southeast Asia (Singapore) |

### 7.5 Geographies

- **Discrete market**, typically contains two or more regions  
- Ensures **data residency**, **sovereignty**, **resiliency**, and **compliance**  
- Fault tolerant against region-wide failures  

High-level geography areas:

- Americas  
- Europe  
- Asia Pacific  
- Middle East and Africa  

Each region belongs to exactly one geography.

---

## 8. Azure Resource Organization

### 8.1 Azure Resource

- Object used to manage a service in Azure  
- Represents the service lifecycle  
- Internally saved as a JSON definition  

### 8.2 Resource Groups

- Logical **grouping** of resources  
- Holds **logically related** resources  
- Common organization strategies:  
  - By **type**  
  - By **lifecycle** (app, environment)  
  - By **department**  
  - By **billing**  
  - By **location**  
  - Or a combination  

### 8.3 Resource Manager

- **Management layer** for all resources and resource groups  
- Provides a **unified language** and tool set  
- Controls **access** and **resource operations**  

Additional info:

- Each **resource must** be in **one and only one** resource group  
- Resource groups have their own **location**  
- Resources in a group can be in **different locations**  
- Resources **can be moved** between resource groups  
- Resource groups **cannot be nested**  
- Design resource groups based on:  
  - Billing  
  - Security and access  
  - Application lifecycle  

---

## 9. Compute & Virtualization

### 9.1 Virtualization

- Emulation of physical machines  
- Different virtual hardware configuration per machine/app  
- Different OS per machine/app  
- Total separation of environments (file systems, services, ports, middleware, configuration)  

### 9.2 Virtual Machines (VMs)

- Infrastructure as a Service (IaaS)  
- Full control over OS and software  
- Supports marketplace and custom images  

Best suited for:

- Custom software with custom configuration needs  
- Lift-and-shift scenarios  

Can run:

- Web apps & services  
- Databases  
- Desktop apps  
- Jumpboxes  
- Gateways, etc.  

### 9.3 Virtual Machine Scale Sets

- Infrastructure as a Service (IaaS)  
- Set of identical VMs  
- Built-in auto-scaling  

Designed for:

- Manually or automatically scaled workloads like web services, batch processing, etc.  

### 9.4 Containers

- Use the host’s operating system  
- VMs emulate **hardware**, containers emulate **OS environment**  
- Lightweight (no full OS per container)  

Benefits:

- Lower development and maintenance effort  
- Lower compute and storage requirements  
- Faster response to demand changes  

Designed for:

- Almost any scenario where lightweight, portable environments are needed  

### 9.5 Azure Container Instances (ACI)

- Simplest and fastest way to run a container in Azure  
- Platform as a Service (PaaS)  
- Serverless containers  

Designed for:

- Small, simple web apps/services  
- Background jobs  
- Scheduled scripts  

### 9.6 Azure Kubernetes Service (AKS)

- Managed container orchestration based on Kubernetes  
- Platform as a Service (PaaS)  
- Highly scalable and customizable  

Designed for:

- High-scale container deployments of many microservices  

### 9.7 App Service

- Enterprise-grade web application hosting  
- Platform as a Service (PaaS)  
- Supports multiple programming languages and containers  

Designed for:

- Web apps  
- REST APIs  
- Mobile backends  

### 9.8 Azure Functions

- Functions as a Service (FaaS), **serverless**  
- Platform as a Service (PaaS)  

Key points:

- Two hosting/pricing models:  
  - Consumption-based plan  
  - Dedicated plan  
- Designed for micro/nano-services  
- Great for event-driven workloads  

### 9.9 Summary of Compute Options (Student View)

| Service                | Type  | Key Use Case                                   |
| :--------------------- | :---- | :--------------------------------------------- |
| Virtual Machines       | IaaS  | Full control, lift & shift, custom software   |
| VM Scale Sets          | IaaS  | Auto-scaled VM workloads                      |
| Container Instances    | PaaS  | Simple, quick container runs                  |
| Azure Kubernetes (AKS) | PaaS  | Large-scale container orchestration           |
| App Service            | PaaS  | Web apps & APIs                               |
| Azure Functions        | PaaS  | Serverless, event-driven functions            |

---

## 10. Azure Networking

- Connects cloud and on-premises environments  
- Provides on-premises–like networking capabilities  

### 10.1 Azure Virtual Network (VNet)

- Logically isolated network in Azure  
- Divided into one or more subnets  
- Enables communication:  
  - Resource-to-resource  
  - Internet  
  - On-premises  
- Scoped to a single region  
- VNet peering allows cross-region communication  

Primary purposes:

- Isolation  
- Segmentation  
- Communication  
- Filtering and routing  

### 10.2 Azure Load Balancer

- Distributes traffic evenly across endpoints  
- Supports inbound and outbound scenarios  
- Used for high-availability scenarios  
- Supports both TCP and UDP  
- Handles internal and external traffic  
- Supports port forwarding  
- Scales to millions of flows  

### 10.3 VPN Gateway

- Specific type of virtual network gateway  
- Secure, encrypted connectivity between on-premises and Azure over the public internet  

### 10.4 Application Gateway

- Web traffic load balancer (Layer 7)  
- Offers Web Application Firewall (WAF)  
- Supports redirection, session affinity, URL routing, SSL termination  

### 10.5 Content Delivery Network (CDN)

- Caches content closer to users to minimize latency  
- Uses multiple Points of Presence (POP) around the world  

---

## 11. Storage Services

### 11.1 Data Types (Concept)

- **Structured**: tables with strict schema and relationships (relational DBs)  
- **Semi-structured**: table-like but flexible schema (key-based records, NoSQL)  
- **Unstructured**: arbitrary files (binaries, images, videos, documents, etc.)  

### 11.2 Storage Account

- A **group of storage services**:  
  - Blob storage  
  - Queue storage  
  - Table storage  
  - File storage  

Key properties:

- Stores files, messages, and semi-structured data  
- Highly scalable (up to petabytes)  
- Highly durable (11–16 nines of durability)  
- Typically the cheapest storage per GB  

### 11.3 Blob Storage

- BLOB = **Binary Large Object** (file)  
- Designed for storing files of any kind  

Three storage tiers:

- **Hot**: frequently accessed data  
- **Cool**: infrequently accessed data (lower availability, high durability)  
- **Archive**: rarely accessed data  

### 11.4 Queue Storage

- Stores small messages  
- Designed for scalable, asynchronous processing  

### 11.5 Table Storage

- Storage for semi-structured data (NoSQL)  
- No need for joins, foreign keys, relationships, or strict schema  
- Designed for fast access  
- Supports many SDKs and programming interfaces  

### 11.6 File Storage

- File shares accessible via SMB protocols  
- Used to extend on-prem file shares  
- Good for lift-and-shift scenarios  

### 11.7 Disk Storage

- Disk emulation for VMs  
- Persistent VM storage  
- Different sizes, types (SSD, HDD), performance tiers  
- Can be managed or unmanaged  

---

## 12. Databases & Data Services

### 12.1 Data Types (Recap)

- **Structured**: relational tables with schema (SQL)  
- **Semi-structured**: flexible schema (key-value, JSON, NoSQL)  
- **Unstructured**: arbitrary files, media, etc.  

### 12.2 Azure Cosmos DB

- Globally distributed NoSQL database service  
- Schema-less, supports multi-region writes and reads  
- Multiple APIs:  
  - SQL  
  - MongoDB  
  - Cassandra  
  - Gremlin  
  - Table Storage  

Designed for:

- Highly responsive, real-time apps (<10 ms latency)  
- Multi-regional applications  

### 12.3 Azure SQL Database

- Relational database as a service (PaaS, DBaaS)  
- Structured data with schema and relationships  
- Rich SQL query capabilities  
- High performance, reliable, secure, fully managed  

### 12.4 Azure SQL Product Family

- **Azure SQL Database** – managed SQL Server–based DB  
- **Azure Database for MySQL** – managed MySQL  
- **Azure Database for PostgreSQL** – managed PostgreSQL  
- **Azure SQL Managed Instance** – almost full SQL Server in PaaS form  
- **SQL on VM** – SQL Server installed on IaaS VM  
- **Azure SQL DW (Synapse)** – massively parallel processing SQL engine  

---

## 13. Azure Marketplace

- **“Azure Shop”** for services and solutions  
- Each product is a template containing one or more Azure services  
- Products delivered by first- and third-party vendors  
- Can include IaaS, PaaS, and SaaS solutions  

---

## 14. Internet of Things (IoT)

**IoT** is a network of internet-connected devices embedded in everyday objects, capable of sending and receiving data (settings, telemetry, etc.).

### 14.1 Azure IoT Hub

- Managed service for bi-directional communication with IoT devices  
- Platform as a Service (PaaS)  
- Highly secure, scalable, reliable  
- Integrates with many Azure services  
- SDK support: C, C#, Java, Python, Node.js  
- Supports multiple protocols (HTTPS, AMQP, MQTT)  

### 14.2 Azure IoT Central

- IoT application platform (SaaS)  
- Industry-specific app templates  
- No deep technical knowledge required  
- Used to connect, manage, and monitor IoT devices  
- Built on IoT Hub and 30+ Azure services  

### 14.3 Azure Sphere

- End-to-end secure IoT solution:  
  - Azure Sphere–certified chips (MCUs)  
  - Azure Sphere OS (Linux-based)  
  - Azure Security Service for secure device-to-cloud communication  

---

## 15. Big Data & Analytics

**Big Data** deals with extraction, processing, and analysis of data too large/complex for traditional tools.

### 15.1 The Three Vs

- **Velocity**: how fast data arrives or is processed  
  - Batch, periodic, near real-time, real-time  
- **Volume**: how much data is processed  
  - MB, GB, TB, PB  
- **Variety**: how structured/complex the data is  
  - Tables, databases, photos, audio, video, social media  

### 15.2 Azure Synapse Analytics

- Big data analytics platform (PaaS)  

Components:

- Spark  
- Synapse SQL  
  - Dedicated SQL pools (provisioned, pay for performance)  
  - Serverless SQL (pay per TB processed)  
- Synapse Pipelines (Data Factory/ETL)  
- Studio (unified workspace)  

### 15.3 Azure HDInsight

- Flexible, multi-purpose big data platform (PaaS)  
- Supports: Hadoop, Spark, Kafka, HBase, Hive, Storm, ML, etc.  

### 15.4 Azure Databricks

- Collaborative big data workspace (PaaS)  
- Notebook + cluster + data + access management in one place  
- Based on Apache Spark  
- Deep integration with Azure data services  

---

## 16. Artificial Intelligence & Machine Learning

### 16.1 Artificial Intelligence (AI)

Simulation of human intelligence and capabilities by computer software.

### 16.2 Machine Learning (ML)

Subcategory of AI where software is **taught** (trained) to draw conclusions and make predictions from data.

### 16.3 Azure Machine Learning

- Cloud-based ML platform (PaaS)  
- **Workspace**: top-level resource  
- **Studio**: web portal for end-to-end ML development  

Key features:

- Notebooks (Python, R)  
- Automated ML  
- Designer (drag-and-drop)  
- Data & Compute management  
- Pipelines for end-to-end workflows  

---

## 17. Serverless Computing

### 17.1 What is Serverless?

Serverless computing is an execution model where cloud provider manages all infrastructure, and you focus on code and logic.

Key points:

- No server management  
- Automatic scaling  
- Pay only for execution time and resource usage  

### 17.2 Azure Functions

- Serverless code platform (FaaS)  
- Designed for nano-service architectures and event-based apps  
- Highly scalable  
- Supports .NET, Java, Node.js, Python, PowerShell, etc.  

### 17.3 Azure Logic Apps

- Serverless integration and workflow service (PaaS)  
- 200+ connectors (Office 365, SAP, Salesforce, etc.)  
- Designed to orchestrate business processes and system integration  
- Low/no-code designer  

### 17.4 Azure Event Grid

- Fully managed serverless event routing service  
- Uses publish–subscribe model  
- Designed for event-based and near real-time applications  
- Integrates with many Azure services as event sources and handlers  

---

## 18. DevOps & Development Tools

### 18.1 What is DevOps?

Set of practices combining **Development (Dev)** and **Operations (Ops)** to:

- Shorten development lifecycle  
- Provide CI/CD (Continuous Integration / Continuous Delivery)  
- Maintain high quality  

### 18.2 Azure DevOps

- Collection of DevOps services:  
  - **Boards**: work tracking  
  - **Pipelines**: CI/CD workflows  
  - **Repos**: Git-based source control  
  - **Test Plans**: manual/exploratory testing  
  - **Artifacts**: package management  

- Extensible via Marketplace (>1000 apps)  
- Evolved from TFS and VSTS  

### 18.3 Azure DevTest Labs

- Create sandbox environments for dev/test (PaaS)  
- Quick setup of self-managed VMs  
- Preconfigured templates and artifacts  
- Policies: quotas, sizes, auto-shutdown  
- Share and automate labs with custom images  

---

## 19. Azure Management Tools

### 19.1 Azure Portal

- Web-based UI for Azure management  
- Designed for self-service, simple tasks  
- Customizable dashboards  

### 19.2 Azure PowerShell

- PowerShell module for Azure  
- Good for automation and scripting  
- Cross-platform (PowerShell Core)  

Example commands:

- `Connect-AzAccount` – log in  
- `Get-AzResourceGroup` – list groups  
- `New-AzResourceGroup` – create group  
- `New-AzVm` – create VM  

### 19.3 Azure CLI

- Cross-platform command-line tool (Python-based)  

Example commands:

- `az login` – log in  
- `az group list` – list groups  
- `az group create` – create group  
- `az vm create` – create VM  

### 19.4 Azure Cloud Shell

- Browser-based shell environment  
- Free to use  
- Supports Azure PowerShell and Azure CLI  
- Accessible from:  
  - Azure Portal  
  - shell.azure.com  
  - VS Code  
  - Windows Terminal  
  - Azure Mobile App  

---

## 20. Azure Advisor

- Personalized consultant service  
- Provides recommendations and best practices for:  
  - Cost  
  - Security  
  - Reliability  
  - Performance  
  - Operational excellence  

- Recommendations are **actionable**  
- Service is **free**  

---

## 21. Network Security Groups & ASGs

### 21.1 Network Security Groups (NSG)

- Filters inbound/outbound traffic to resources in VNets  
- Uses rules defined by:  
  - Source/destination (IP, service tags, ASGs)  
  - Protocol (TCP, UDP, Any)  
  - Port or port ranges  
  - Direction (inbound, outbound)  
  - Priority (evaluation order)  

### 21.2 Application Security Groups (ASG)

- Group VMs in a VNet logically  
- Simplifies NSG rule management by grouping instead of using IPs  

---

## 22. Routing & User-Defined Routes

### 22.1 Routing

Process of finding/selecting a path for traffic across networks.

### 22.2 User-Defined Routes (UDR)

- Custom static routes to override Azure’s default routing  
- Managed via Route Table resources  
- Associated with subnets  

---

## 23. Firewalls

### 23.1 Firewall Concept

Firewall is a network security service that monitors and controls incoming and outgoing traffic.

### 23.2 Azure Firewall

- Managed, cloud-based firewall service (PaaS)  
- Built-in high availability and scalability  
- Inbound and outbound rules  
- Supports FQDN-based rules  
- Integrated with Azure Monitor for logging  

---

## 24. DDoS Protection

### 24.1 DoS & DDoS

- **DoS (Denial of Service)**: attack that disrupts a service  
- **DDoS (Distributed DoS)**: same attack but from many sources  

### 24.2 Azure DDoS Protection

- DDoS protection service in Azure  

Tiers:

- **Basic**: enabled by default for Azure platform  
- **Standard**: extra mitigation and monitoring for VNets  

Features:

- Detects malicious traffic and blocks it while allowing legitimate traffic  
- Prevents extra costs in auto-scaling environments  
- Uses machine learning for traffic pattern analysis  

---

## 25. Identity, Authentication & Authorization

### 25.1 Identity

- A user with username/password  
- Also applications or servers with secrets/certificates  

### 25.2 Authentication

- Verifying/confirming identity  

### 25.3 Authorization

- Ensuring authenticated identities only access allowed resources  

### 25.4 Access Management

- Controlling, verifying, tracking, and managing access  

### 25.5 Azure Active Directory (Azure AD)

- Identity and access management service  
- Manages: users, groups, apps  
- Controls access to subscriptions, groups, roles, etc.  
- Used by: Azure, Microsoft 365, Office 365, consumer services  

### 25.6 Multi-Factor Authentication (MFA)

- Uses more than one factor to prove identity  

Factor types:

- Knowledge: something you know (password, PIN)  
- Possession: something you have (phone, token)  
- Inherence: something you are (fingerprint, face, voice)  
- Location: somewhere you are (GPS)  

Supported by Azure AD via simple configuration.

---

## 26. Azure Security Center / Defender

- Centralized security management and posture service  
- Integrated with Azure Advisor  

Tiers:

- **Free (Defender OFF)**: continuous assessment, security score, recommendations  
- **Paid (Defender ON)**: hybrid security, threat protection, vulnerability scanning, JIT VM access, etc.  

---

## 27. Azure Key Vault

- Managed service for securing sensitive information (PaaS)  

Stores:

- Keys  
- Secrets  
- Certificates  

Key features:

- High integration with other Azure services  
- Centralization of secrets  
- Access monitoring and logging  

---

## 28. Role, RBAC & Access Control

### 28.1 Role

- Role definition = collection of allowed actions  
- Answers: **“What can be done?”**  

### 28.2 Security Principal

- Identity that can be assigned a role (users, groups, apps)  
- Answers: **“Who can do it?”**  

### 28.3 Scope

- One or more resources where access applies  
- Answers: **“Where can it be done?”**  

### 28.4 Role Assignment

- Combination of role definition + security principal + scope  

### 28.5 Azure Role-Based Access Control (RBAC)

- ARM-based authorization system  
- Fine-grained access control  

Hierarchy:

- Management Groups  
- Subscriptions  
- Resource Groups  
- Resources  

Supports built-in and custom roles.

---

## 29. Azure Resource Locks

- Prevent accidental deletion or modification  
- Used alongside RBAC  

Types:

- **ReadOnly**: only read actions allowed  
- **CanNotDelete**: all actions except delete allowed  

Scope:

- Inherited hierarchy: Subscription > Resource Group > Resource  
- Management Groups cannot be locked  

Only Owner and User Access Administrator can manage locks.

---

## 30. Azure Resource Tags

- **Key–value pairs** attached to resources  
- Used for: organization, governance, security, operations, cost, automation  

Common strategies:

- Functional: `environment = production`  
- Classification: `classification = restricted`  
- Finance: `department = finance`  
- Ownership: `owner = adam`  

Apply to:

- Resources  
- Resource groups  
- Subscriptions  

Not inherited by default.

---

## 31. Azure Policy

- Ensures governance, security, compliance, and cost control  

Focus:

- Resource **properties** (RBAC focuses on **actions**)  

Components:

- **Policy definition**: condition + effect (deny, audit, append, modify)  
- **Policy initiative**: group of policy definitions  
- **Policy assignment**: applies definitions/initiatives to scopes  

Scopes:

- Management groups  
- Subscriptions  
- Resource groups  
- Resources  

Supports exclusions and remediation tasks.

---

## 32. Azure Blueprints

- Package of Azure artifacts:  
  - Resource groups  
  - ARM templates  
  - Policy assignments  
  - Role assignments  

Concepts:

- **Blueprint definition**: what to deploy (pattern)  
- **Blueprint assignment**: where to deploy (scope)  

---

## 33. Cloud Adoption Framework

### 33.1 Cloud Adoption

Strategic move to use cloud in business.

### 33.2 Cloud Adoption Framework Components

Provides:

- Tools  
- Best practices  
- Guidelines  
- Documentation  

### 33.3 Strategy

1. **Understand your motivation** – Why move?  
2. **Business outcomes** – What to measure?  
3. **Business justification** – ROI analysis (TCO, pricing, cost management tools)  
4. **First project (POC)** – Choose a suitable low-risk project  

### 33.4 Plan

1. **Digital estate** – inventory assets; choose “5 Rs”: Rehost, Refactor, Rearchitect, Rebuild, Replace  
2. **Organization alignment** – align people and roles  
3. **Skills readiness** – address skills gaps  
4. **Cloud adoption plan** – combine into one plan  

### 33.5 Ready

1. Azure Setup Guide  
2. Azure Landing Zone  
3. Extend landing zone  
4. Review best practices  

### 33.6 Adopt

**Migrate:**

- First migration  
- Migration scenarios (VMs, apps, data, VMware, etc.)  
- Best practices & process improvement  

**Innovate:**

- Business value consensus  
- Innovation guide (choosing tools)  
- Best practices & continuous improvement  

### 33.7 Govern & Manage

- Define governance solutions (compliance, security, risk control)  
- Manage cloud operations (stability vs cost, evolution with business needs)  

### 33.8 Organize

- Clarify responsibilities (e.g., RACI matrix)  

---

## 34. Trust, Compliance & Sovereign Regions

### 34.1 Key Documents/Portals

| Document/Website                | Info                                                        | Offers                                           | Audience                                      |
| :------------------------------ | :---------------------------------------------------------- | :---------------------------------------------- | :-------------------------------------------- |
| Microsoft Privacy Statement     | Collection, purpose, usage of personal data                 | All Microsoft services                          | Everyone                                      |
| Online Services Terms (OST)    | Licensing terms, usage rights and restrictions              | Azure, Microsoft 365, Bing Maps, etc.          | Organizations, legal teams                    |
| Data Protection Addendum        | Data processing obligations for both Microsoft and customer | Microsoft Online Services                       | Legal and security teams                      |
| Trust Center                    | Portal for security, compliance, privacy, best practices    | All Microsoft Online Services                   | Security, legal, admins, managers             |
| Azure Compliance Documentation  | Compliance focus for Azure                                  | Azure                                           | Legal, security, Azure admins, managers       |

### 34.2 Azure Sovereign Regions

- **Azure Government** (US):  
  - Separate Azure instance  
  - Physically isolated  
  - Only cleared personnel  
- **Azure China**:  
  - Separate Azure instance  
  - Physically isolated  
  - Operated by 21Vianet  

---

## 35. Cost-Affecting Factors

### 35.1 Base Cost Drivers

- **Resource types**: each has its own pricing metrics  
- **Offers**: Enterprise, Web Direct, CSP, etc.  
- **Location**: prices differ by region  
- **Bandwidth**: ingress/egress network data  

### 35.2 Savings Options

- Reserved instances  
- Hybrid benefits  

---

## 36. Reservations, Spot, Hybrid Benefit & Cost Tools

### 36.1 Azure Reservations

- Prepay for 1 or 3 years to get discounts  

Examples:

- Reserved instances: VMs  
- Reserved capacity: Storage, SQL vCores, Databricks, Cosmos DB  

### 36.2 Azure Spot VMs

- Use unused VM capacity at deep discount  
- Capacity can be taken away anytime  
- Best for interruptible workloads (batch, dev/test, etc.)  

### 36.3 Azure Hybrid Benefit

- Use existing licenses in Azure:

Examples:

- Windows Server → Azure VM  
- RedHat / SUSE → Azure VM  
- SQL Server → Azure SQL DB, SQL Managed Instance, SQL on VM, SSIS in Data Factory  

### 36.4 Pricing Tools

- **Pricing Calculator** – estimate Azure costs  
- **TCO Calculator** – compare on-prem vs Azure total cost  

---

## 37. Azure Cost Management & Optimization

### 37.1 Azure Cost Management

- Central service for usage and billing reports  
- Self-service cost exploration  
- Budgets & alerts  
- Cost recommendations  
- Automated exports  

### 37.2 Minimizing Costs

1. Use Pricing Calculator to choose low-cost regions respecting latency and compliance  
2. Use Hybrid Benefit and Reservations  
3. Use Cost Management for monitoring and alerts  
4. Automate environment lifecycles  
5. Use autoscaling features  
6. Use Azure Monitor to find underutilized resources  
7. Use tags & policies for governance and cost control  

---

## 38. Service Level Agreements (SLA)

### 38.1 SLA Concept

- Formal agreement between provider and customer  
- Describes promised **availability** of a service  
- Services typically range from 99% to 99.999%  
- Free services often have no SLA  
- Broken SLA → service credit (discount)  

### 38.2 Example Monthly Downtime

| SLA     | Monthly Downtime |
| :------ | :--------------- |
| 99%     | 7h 18m 17s       |
| 99.5%   | 3h 39m 8s        |
| 99.9%   | 43m 49s          |
| 99.95%  | 21m 54s          |
| 99.99%  | 4m 22s           |
| 99.999% | 26s              |

### 38.3 Composite SLA

**Logical AND** (adding dependency):

\[
\text{Availability(S1 AND S2)} = \text{Availability(S1)} \times \text{Availability(S2)}
\]

**Logical OR** (adding redundancy):

\[
\text{Availability(S1 OR S2)} = 1 - (\text{Unavailability(S1)} \times \text{Unavailability(S2)})
\]

---

## 39. Service Lifecycle

- Each Azure service has its own lifecycle  

Stages:

- **Public preview**:  
  - Beta stage  
  - For testing, not production  
  - No SLA, limited regions, possible changes  

- **General availability (GA)**:  
  - Production-ready  
  - Preview features often appear first in the Azure Portal Previews ([https://preview.portal.azure.com](https://preview.portal.azure.com/)).

---
