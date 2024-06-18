# Introduction 
Modern server management is heavily integrated with virtualization and cloud based deployments. 

# Objectives 
- Understand virtualization concepts
- Understand cloud computing concepts
- Understand on premises versus cloud deployments

# Purpose and operation of virtualization
Virtualization technologies revolutionized the delivery of IT services. The rise of enterprise class virtualization has altered the server lifecycle. Sysadmins must understand virtualization concepts and be prepared to work with virtualized deployments. 

# Virtualization Concepts
Virtualization represents a very significant portion of modern server deployments. Sysadmins helps decade whether to deploy a traditional server installation or virtualize a server, keep in mind that its increasingly difficult to justify the added costs and maintenance of traditional servers that have a single OS installed.

It starts in the hardware layer, then a hypervisor, then its a guest VMs and a virtual machine manager. 

A basic virtualization deployment suffers from a single point of failure (the host system) that impacts every guest VM on that server. For this reason, redundancy and high availability are essential for virtualization. Virtualization hosts should have redundant hardware, such as HDDs, NICs, and power supplies. 

Virtualization begins with a single physical server, referred to as the host system. The host is usually a powerful server with redundant hardware to help ensure performance and availability.   

Next, a virtualization layer of software called a hypervisor is added to the hardware. The hypervisor allocates resources to VMs and there are two types of hypervisors. 

- Type 1: Virtualization software is installed directly on the physical server, without using a traditional OS layer between the hardware and the hypervisor. The hypervisor acts as its own OS. Examples include VMware ESXi, Microsoft Hyper-V, and KVM.

- Type 2: A traditional OS, such as Windows Server, is installed directly on the physical server, and then the hypervisor software is added and runs within the OS. Examples include Oracle VirtualBox and VMware Workstation. 

Type 2 hypervisors are sufficient for smaller environments such as testing or projects. However, enterprise-class virtualization requirements may justify the use of type 1 hypervisors. 

Virtualization guests are the VMs carved from the physical host server's available resources by the hypervisor. VMs are individually allocated a portion of the hardware, including processor time, RAM, storage capacity, and network access. 

# Manage Virtualization Resources 
Virtualization relies on a single hardware deployment that then supports one or more VMs. The VMs are each allocated some quantity of the hardware's overall resources. Some resources must also remain unallocated to the VMs and available to the host hypervisor or OS. 

System administrators must ensure that the host server has enough physical hardware resources to meet the needs of the VMs. The server must be equipped with more hardware resources than the anticipated use requires. 
For example, to provide the VMs with plenty of network bandwidth, the administrator installs multiple NICs and configures them to use network teaming. The combined bandwidth of the NICs is higher than the anticipated needs. 

It is possible to over allocate server resources. This feature is one of the main goals of virtualization. By over allocating processor resources to multiple VMs., it is possible to make better use of overall processor time. This decision to do so requires a great deal of monitoring, over allocating without solid info can negatively impact the performance of the host server and all the guest VMs. 

The quantity of hardware resources granted to VMs is managed dynamically to meet changing needs. System admins can allocate additional hardware to the VM to match the increased demand. 

# Virtual Networking 
Virtualization also takes place at the network layer. VMs may have one or more virtual network interface cards (vNICs). These vNICs are configured like physical NICs and are attached to virtual switches. Each virtual NIC has its own MAC address and IP address to permit the VM to participate on a physical or virtual network as an independent node. The VM can join a Virtual Local Area Network (VLAN). Virtual switches are used to better manage network traffic. 

Virtual machines can share a virtual bridge with the host device, which enables network access for the virtual machines. Virtual machines typically have four options for network access: 

- None: as if they have no NIC installed. 
- Local: network access only to other virtual machines on the same host. 
- Host-only: access only to the host computer and not to the physical network or internet. 
- Bridged: access to the physical network or internet. 

Bridged or direct access is useful for virtual machines acting as production servers, such as Domain Name System (DNS) or webservers. 

From the perspective of the client computers, the virtual machines are normal servers on the network. Local or host-only access is useful in test or development environments where the virtual machines need to be isolated. 

Network address translation (NAT) is a method for substituting public and private IP addresses in IPv4 packet headers. The private IP address ranges are only used on internal networks and not valid on the external public Internet. NAT is a service that runs on routers or within virtualization hypervisors to provide valid addressing between two networks. 

The host hypervisor uses NAT to permit network traffic to move between network segments and even between the internal local area network's private IP address scheme and the public IP addresses of the Internet. The hypervisor also provides bridging between the host server's physical NIC and the vNICs for the VMs. 

There are various management consoles available for VMs. Type 2 hypervisor likely have a basic console that runs locally and manages any local VMs. 

Enterprise virtualization solutions that rely on Type 1 hypervisors have a more centralized management interface. Microsoft and VMware install consoles on the administrator's workstation that can then connect to one or more virtualization hosts and permit centralized remote administration. 

VMs may also be managed from the command line. Such administration permits efficient, scheduled, consistent, and automated management.   

# The Purpose and Operation of Virtualization 
Cloud computing takes the concept of virtualization a step further. Servers hosted in the cloud are still VMs. They are hosted in a cloud service provider (CSP) datacenter. Cloud computing offloads responsibility for various aspects of the server lifecycle from your enterprise to the CSP. 

Cloud computing is prevalent in today's IT infrastructure. When standing up a new server, once of the earliest discussion points should be whether to deploy the server on premises or in the cloud. 

# Cloud Characteristics
There are five characteristics defined by NIST that describes cloud computing.
- On demand self service: resources are provisioned when needed by the consumer without relying on the CSP.
- Broad network access: services are available on the business network or the internet from most kinds of network connected devices. 
- Resource pooling: compute resources are pooled together and then allocated to tenants on an as needed basis.  
- Rapid elasticity: resource use is scaled up and down as needed, permitting consumers to pay for the quantity of resources that they need at any given time. 
- Measured service: resource utilization is monitored and billed based on actual use. 

Cloud computing changes how organizations manage capital expenditure (CapEx). 

# Cloud Deployment Models
There are three primary cloud deployment models, with a fourth that is simply any combination of the other three. These models define who is responsible for the data center that hosts the underlying infrastructure of the cloud services. 

- Private cloud
- Public cloud
- Community cloud
- Hybrid cloud

A private cloud consists of one or more data centers that provide services exclusively to a single organization, and these are owned and maintained by that organization. They provide significant data security because hardware resources are not shared across multiple clients, but this is expensive. Example, an organization owns a data center, it has IT staff of cloud admins to manage the data center, and this allows the organization to offer cloud services to other employees.  

A public cloud solution consist of data centers owned and maintained by CSPs that then share resources of the data centers to customers. Customer data is dynamically allocated to available hardware resources as needed. This provides cost savings, but an increased risk to data due to shared resources. Examples of this are CSPs such as AWS, Azure, and Google Cloud.

Community clouds exist in a data center owned and maintained by several organizations, and its resources are available exclusively to those members. This provides cost savings and a higher degree of security. Example, organizations have partnered with each other to invest in a data center and the IT staff to support it. 

The hybrid cloud model is any combination of the above three cloud deployment models. An organization may choose to store some data in a private cloud deployment for security but other data in a public cloud deployment for cost savings.

# Cloud Service Models
There are many models available for cloud service models. One way to understand the service models is to consider whether responsibility for support lies with the CSP or the organization.    

Software as a Service (SaaS): Consumers have access to the software, but the responsibility for installing, maintaining, patching, and upgrading that software lies with the vendor. The vendor is also responsible for supporting the underlying hardware and the OSs that run the software. 

Platform as a Service (PaaS): The CSP supports the service structure, and consumers then populate and use that structure. The service structure may be databases or development environments. Consumers are also responsible for the day to day management of the platform. Support for the underlying hardware and OSs lies with the vendor. 

IaaS: Consumers access hardware that is made available and maintained by the CSP. Consumers install and maintains OSs and applications on that hardware, without having to absorb the cost of hardware support. IaaS is essentially the use and control of VMs hosted in someone else's data center.  

# Cloud Service Providers 
There are many key players in the cloud services realm, but three of the most common are Amazon, Microsoft, and Google. All three of the major CSPs satisfy the three cloud service models. They each provide many different options tailored to meet the IT needs of almost any business. 

Cloud server admins must understand the security responsibilities of the organization and the CSP. This relationship is called the shared security model. The CSP is responsible for the physical security of the data center and hardware availability. The organization is responsible for the security of the data housed on that hardware.  

# The Purpose and Operation of Virtualization 
Sysadmins have to consider choosing between an on-premises or a cloud-based deployment. Service availability, cost, control, and security are factors. Not all services and applications are hosted in the cloud and not all industry regulations will permit cloud deployments.  

# On-Premises, Physical Server
The traditional server infrastructure has included a secured server room containing one or more racks of physical servers. Each server has a single OS installed on it. This sort of deployment allows for customized hardware and applications solutions, these are less flexible than on premises or cloud virtual deployments.

The organization is responsible for all aspects of maintaining the servers, provisioning, administration, security, troubleshooting, and purchasing.  

The most important aspect of maintaining physical servers is the ability to retain control of the server itself and the data stored on it. 

# On-Premises, Virtual Server
On premises virtual servers are similar to physical server deployments, but VMs often provide greater scalability, disaster recovery, and high availability. Custom hardware or applications may be more difficult with virtualized servers. 

Like on-premises physical server deployments, on-premises virtual servers allow an organization to retain complete control of the hardware, OS, applications, and data.  

# Cloud, Virtual Server
Cloud services remove the direct support costs and effort for hardware, patching, and other admin tasks. At the same time, cloud virtualization may increase disaster recovery and high availability. 

Cloud services provide simplified licensing and a pay as you go model, resources are easily scaled depending on requirements. Organizations lose a certain amount of control when it comes to cloud based deployments. Access to resources is also dependent on a reliable and sufficiently fast internet connection. 

# On-Premises Vs Cloud Deployments
Small and medium-sized organizations may prefer a cloud deployment due to its flexibility and low initial costs. Organizations with unique or high security requirements may choose an on-premises deployment to retain full control of the data and services. 

# Summary 

1. What cloud based services are you using at home? At work?

- I use AWS to set up a testing environment. 

2. What benefits does the scalability of virtualization bring to the services hosted on servers?

- The benefits are many, such as quick deployment, flexibility in scaling up and down, and data can be duplicated for redundancy and availability.  