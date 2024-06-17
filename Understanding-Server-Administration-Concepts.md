# Exam Objectives
1. You must understand the difference between workstations and servers, the server lifecycle, and the four major subsystems of a computer.
2. Systems administrators are responsible for managing the server and network hardware lifecycles, documentation, and security. 
3. The primary skill of a systems administrator is problem-solving. 

# Servers and Workstations
- Workstations are usually assigned to end-users. They do not have redundant hardware, nor high performance capabilities, and have a client OS installed. Workstations are optimized for a single user and support single-user applications.

- Servers have hardware designed for high performance and redundancy. Often, a server has multiple network interface cards (NICs), power supplies, and HDDs. They also have lots of random access memory (RAM), multiple powerful central processing units (CPUs), and typically have a server OS installed. Server OSs are optimized for multiple users, support multiuser applications, and a more streamlined user interface. 

# Security 
End-user workstations are often exposed on the user's desk and laptops may be removed from business premises. This represents a very significant security risk of damage, theft, loss, and data exposure. 

Servers must be physically secured, this means that they are housed in a locked server room, and there are 
backups and redundant hardware to maintain a high degree of availability. 

# Server Lifecycle
The term "lifecycle" normally specifies four phases: procurement, usage, end of life, and disposal/recycling. The deployment of a server is often referred to as "stand up" the server. 

# The Four Major Subsystems
Computer systems are specified based on the four major subsystems. These subsystems are a useful measurements for the system's performance. 

The four subsystems:
- Processor: The CPU represents the amount of processing power the system has available. 
- Memory: The RAM represents storage capacity available to the CPU for quick access to data. 
- Storage: The storage drives represents storage capacity and access speeds available for the OS and user data. 
- Network: The capacity for sending and receiving information across the network. 

# Server OSs
There are two types, Linux and Microsoft, and there are significant differences between the two. 

Linux has Red Hat Enterprise Linux (RHEL) for large scale business deployment. Linux is licensed under the General Public License (GPL) and is an open-source OS. This means that the source code is available to anyone to be modified, redistributed, and free to download. 

The Microsoft Windows Server OS is very common and is closely related to the Windows desktop OS. Windows is a closed source OS. That means that the code is not available to be modified or redistributed. Available for purchase from Microsoft or resellers.  

# Troubleshooting Methods 
It is important to have a methodology for troubleshooting. These are the basic steps in a troubleshooting methodology. 

- Identify the problem.
- Determine the scope of the problem. 
- Establish a theory of probable cause/question the obvious.
- Test the theory to determine the cause
- Establish a plan of action. 
- Implement the solution or escalate the issue.
- Verify full system functionality. 
- Implement preventive measures
- Perform a root cause analysis. 

Document findings, actions, and outcomes throughout the process. 

# Managing Licenses
You need to compare open-source and proprietary licenses and investigate license models. A responsibility of a sysadmin is to understand and maximize software licensing. 

A software license is a legal contract that governs the distribution and use of software. They define how many installations the software are allowed or how many concurrent users are allowed to use it. 

There are two types of licensing structures, traditional proprietary software license and the free and open source software (FOSS). Microsoft Windows Server is governed by a proprietary license, and Linux is governed by FOSS license. 

In FOSS model, users are free to use, modify, and re-release software. This means there is not necessarily reliable vendor support or documentation, but its no cost and free to modify. 

In the proprietary model, the source code is hidden and users are not allowed to modify, nor re-release the software. They also come with associated purchase cost be it subscription or volume based. They have more reliable vendor support and documentation. 

# Maintenance and Support Plans
Just because you have the legal right to use a piece of software or install an OS does not necessarily entitle you to vendor support for the product. Check terms and conditions. 

# Licensing Models
There are many different license models.

- Subscription: Permits the use of software hosted in the cloud. 
- Volume licensing: a single license that covers a specified number of installations.
- Per-instance: One license for each instance of the software installed.
- Per-concurrent-user: One license for each software instance in use by a user. Less expensive than per seat. 
- Per-seat license: One license for each potential user of the software.
- Per-server: Client access licenses (CALs), determines the number of simultaneous connections that clients may make on the server. 
- Per-socket: License allocated to each processor socket that is enabled on the server's motherboard. 
- Per-core: Licenses allocated to each processor core that is enabled on the CPU.
- Site-based: Permits the installation of software within a specified site, building, or organization.
- Node-locked: Licenses stored on a single node or on a USB dongle, and any number of instances of the software may run on that node. 

Your organization must be able to prove license compliance if it is audited. 

# Version Compatibility
Licenses may permit users to use a specified software version and any version previous to that one. This is what license backward compatibility can come into play. Licenses that are forward compatible permit the use of the current software version and one or more future releases of the software.  

# Summery 
Sysadmin's role includes understanding the server's place in the network as a components that provides services to end user workstations or remote clients. 

1. Compare and contrast proprietary licensing versus open source. What are the benefits and drawbacks of each?

- Both types of licensing are night and day when you compare them. For FOSS, the benefit is that there is no startup cost, features can be introduced by the community, but there is no reliable vendor support. Proprietary licensing has some costs associated with it's purchase, you get reliable vendor support, but the source code can not be modified or seen. 

- Overall, the choice of which licensing to choose largely depends on the organizations needs and objective. If price is not an issue and you need reliability then proprietary is the way to go. If cost and the need to modify the software are top of mind, then FOSS will fulfill your needs.   


