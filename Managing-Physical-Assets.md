# Introduction
Servers are critical physical assets for the organization. They have a lifecycle and must be inventoried. Supporting documentation must be created, updated, and made accessible to those that need it. 

# Objectives 
- Understand asset management concepts 

- Manage documentation 

# Understand Asset Management Concepts 
Servers are maintained through a lifecycle that includes procurement, OS, and software installation, and decommissioning. During this lifecycle, an accurate inventory is necessary to ensure the server is effectively managed. 

# Server Lifecycle 
In the case of servers, the lifecycle begins with the procurement process. Next comes the usage phase, which is the majority of the server's lifecycle, when it fulfills its role providing services. The server reaches its end of life phase when the hardware is too outdated for continued support. At that point, the server is disposed of. 

For procurement, the administrator defines the server's specifications based on its intended use and then decides whether to deploy the server as a new physical device, a new on-premises VM, or a new cloud based VM. Hardware capabilities, such as storage capacity and available memory, must also be decided. 

The procurement process includes the following:

- Understanding the business requirements

- Identification of supplies, perhaps through a Request for Proposal (RFP) process 

- Pricing and contract negotiation 

- Finalization and shipping of the product

Choices are made to either purchase or lease server hardware during the procurement phase. Security concerns and warranty/service plan options are considered at that time as well. 

Many organizations are proactively building security requirements into the procurement process. These requirement process may be written into the RFP or other documentation. Examples of requirements include the use of MFA, encrypted network protocols, and a mature patching mechanism. 

For usage, a physical server is installed in the rack, provided with power, network connectivity, and adequate cooling. VMs, whether deployed on-premises or in the cloud, are provisioned with resources to meet the anticipated workload. Next, the appropriate server OS is installed, updated, and configured. Server applications are installed and updated at this time, too. Finally, the server's performance baseline is measured and documented. 

The usage phase includes the following:

- Hardware performance testing and baselining 

- Standing up the server in production, including OS installation, configuration management, and security settings. 

- Patching, updating, and maintaining the hardware and software. 

- Firmware management 

For end of life, server hardware usually has a useful life span of 3-7 years. This estimate is based on replacement components for the server, device driver and application compatibility, and OS support for older hardware. In addition, older hardware does not tend to provide adequate performance compared to newer devices. Older servers may be reprovisioned and given a new role in the organization. Many functions do not require powerful hardware, which allows older servers to be reused. 

Microsoft supports for its Windows Server OSs for about 12 years after the initial release. Microsoft announces the "end of life" for products well in advance. Linux tends to have a very long OS lifecycle with a great deal of backward compatibility. 

Servers may reach their end of life phase earlier due to virtualization. In many cases, a server that was initially deployed on physical hardware may later be converted to a VM hosted on premises or in the cloud. Virtualized servers often have many advantages over physical servers. 

For disposal/recycling, most computer hardware, including servers, must be disposed of according to specific standards. Some computer components are potentially hazardous. Check with disposal or recycling centers to ensure that they are properly equipped to deal with server hardware. 

One of the most critical aspects of server disposal is data protection. For this reason, HDDs are usually removed and physically destroyed, and then the rest of the server is disposed of. Hard disk destruction can be done with specialized shredders. In some cases, it may be sufficient to encrypt the HDD rather than physically destroying it. 

It is not enough to delete data on a hard drive or to reformat the drive. The data that was stored on the drive is still present after a delete or a reformat task and may be recovered relatively easily. 

# Leasing Versus Owning and Service Plans
Traditionally, organizations purchased servers and related hardware outright. These purchases represent a significant CapEx or upfront cost. Such a purchase may be a risk because agile services and business initiatives frequently change during the server's lifecycle, rendering the server unsuited to the demand placed upon it. 

Leasing server hardware may be an attractive option for the organization. Some hardware providers have lease options that include lease to own or temporary lease. 

The possible benefits of leasing server hardware including the following: 

- Reduced CapEx/low upfront cost

- Reduced total cost of ownership (TCO)

- Simplified budget with predictable monthly payments

- Protection against hardware obsolescence 

- Possible ownership of the hardware at the end of the lease. 

Your organization is still responsible for configuration and managing the server hardware, although there may also be a service plan negotiated as part of the lease. 

Server hardware typically includes a warranty against manufacturer defects. During the procurement phase of the server's lifecycle, you should understand and document the warranty details so that you can quickly reach out to the vendor in the event of a suspected hardware defect. 

Many vendors offer tiered service plans that help to ensure the availability of your servers. Replacement components may be delivered and possibly even installed by the vendor, depending on the service plan. 

The following are examples of possible repair locations and response times that may be built into service plans:

- On-site, four-hour response time, same business day. 

- On-site, same business day

- On-site, next business day 

# Inventory Management 
Accurate management of an IT inventory is critical and can mitigate various risks. The benefits include accurate licensing and informed purchasing. Servers include multiple methods by which they can be inventoried. 

Accurate IT asset management is an essential part of the sysadmins job. There are risks, both financial and technical, then assets are not well inventoried or labeled. Most organizations use an automated system to manage server, workstation, and network device inventory. 

Possible risks of not tracking assets are

- License violations 

- Misinformed purchasing decisions 

- Inadequate security 

It is crucial to track IT assets to ensure that all resources are correctly licensed, understand what resources are available, and know what resources need to be secured. 

Automated systems can be used to help you manage your IT assets. There are many different systems, here are a few common considerations:

- Automation 

- Reporting 

- Comprehensive 

- Coverage throughout the device's lifecycle 

Microsoft's System Center Configuration Manager (SCCM) is a very common inventory solution. 

There are many aspects of the server to be tracked, and the organization needs a consistent way of identifying the server. Remember, the server's host name and IP address are not likely to be consistent throughout its lifecycle. 

Tracking servers:

- Make and model

- Serial number

- Asset tags or labels

- Basic input/output system (BIOS)

- OS 

# Manage Documentation 
Documentation that supports the server and network infrastructure is an effective tool for troubleshooting and day to day management. Baselines, workflow diagrams, and change management also help you to understand your environment better. 

# Configurations and Baselines 
Standing up or deploying a new server should be documented and standardized. Standardization is easily accomplished with VMs by using templates, which allow for consistent and efficient deployments. 

Standardized components:

- OS versions

- Security software, such as antivirus or anti-malware solutions. 

- Local account configuration for the admin and root accounts.  

- Storage and RAID array configuration. 

- BIOS password configuration (if using physical hardware)

Each server should have a performance baseline that documents its normal behavior; this permits admin to empirically understand whether its performance has changed radically. 

Baselines, and the related performance monitoring, begin with the four major subsystems of the server: processor, memory, storage, and network. Each subsystem is monitored, although the relative importance of each varies depending on the services the server provides. 

Monitoring a Microsoft SQL Server deployment includes different information than monitoring an Active Directory (AD) Domain Controller or a Linux Apache webserver. 

Here are a few examples of Microsoft Performance Monitor objects and counters that are used for an initial server baseline: 

- Processor% Processor time 

- Processor % User time

- Memory - Pages/sec

- Network Interface - Transfers/sec

- Physical Disk - Disk Transfers/sec

- Physical Disk - Average disk queue length 

Gather real-time performance information by using various built-in Windows Server and Linux tools. This helps you understand your server's overall performance better. 

Windows Tools:

- Task Manager

- Resource Monitor

- Reliability Monitor 

Linux Tools: 

- Sar

- Top

- Uptime 

# Design Documents 
