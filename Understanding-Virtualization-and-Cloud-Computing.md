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

