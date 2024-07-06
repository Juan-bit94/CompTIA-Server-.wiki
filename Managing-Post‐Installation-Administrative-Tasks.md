# Introduction 
Post-installation administrative tasks are essential to the performance, utility, and security of servers. These tasks are governed by good administrative practices, proper service configuration, and server hardening. 

# Objectives 
- Understand secure administration practices 

- Configure services

- Configure server hardening 

# Understand Secure Administration Practices 
Secure administration begins with managing user identities, which are represented by user accounts and typically proven via passwords. The passwords are governed by password policies. Groups represents collections of users that have similar security requirements, such as access to particular files, folders, printers, and other resources. Windows and Linux users, groups , and permissions are managed efferently from each other. 

# Managing Users and Groups 
One of the most fundamental concepts of system administration is user accounts. Users must identify themselves to the system so that it can configure security settings and user preferences. Once the system knows who you are, it knows that you should and should not be allowed to do. The management of user accounts is directly related to access control through permissions. 

Most sysadmins who work with Windows Server use the GUI. To create a local user account, open the local users and groups console. One way to access this console is from the Computer Management console. You can configure a user name and other settings in the user account. This console is also where you set the local user account password. 

Note: For networks larger than ten users, Microsoft recommends a centralized approach to managing users. This AD approach centralizes the user accounts to a database so that any modifications to them occurs in one place. Local user accounts, such as those discussed above, are stored only on the individual server where they are created, and they only have access to that server's resources.   

Linux servers are usually managed from the command line. There are three Linux commands to keep in mind for managing user accounts. 

- useradd: This command creates a new local user

- usermod: This command modifies an existing local user. 

- userdel: This deletes an existing local user. 

Note: Some Linux distros rely on the adduser command to create local user accounts. You may need to use one command or the other, depending on your distribution. 

Managing user accounts and their access to resources, such as files and folders, is cumbersome in large networks. By using group accounts, admin can associate many users with similar security or organizational requirements into a single unit and then just manage that unit. 

Imagine if your company purchased a print device for all 100 members of the Sales department to use. Without groups, you would have to grant each of the 100 user accounts access to the printer individually. 

You use the same console to create groups in Windows Server that you used to create users. You can configure settings, such as group name, description, and members. You can create a new local group account in the Local Users and Groups console on Windows Server. 

You use three commands to manage groups that are similar to user management commands, for Linux distros. 

- groupadd: This command creates a new local group

- groupmod: This command modifies an existing local group

- groupdel: This command deletes an existing local group.  

Adding a user to a group in Linux is considered to be a modification of the user. The command to add the user01 user account to the Sales group is: usermod -aG Sales user01 

Note: Recall that you can use man usermod to display an explanation of the available command options. In this case, the options are -aG (remember that these are case sensitive)

Note: Users can be members of multiple groups in both Windows and Linux. This feature is useful, but it can make troubleshooting permissions issues more challenging. 

The management of user accounts and groups is a great example of administrative delegation. In may cases, junior IT staff members are given a specific area of responsibility, such as account management. Rather than grant them full privileges, such as with the Linux root user account of the Windows Domain Administrator account, it is better to delegate the specific level of access required, no more and no less. If the administrator should only be able to manage accounts, then there is no reason to grant them privileges to manage DNS configurations. 

# Password Policies
It seems as though passwords have always been a challenge for sysadmins to manage. Users do not understand that they really are the targets of a great many attacks and that they are responsible for business security. Users often seem to spend a lot of time thinking about how to circumvent password polices. 

Here are the standard password guidelines 

- Complexity: Use a combination of words, letters (upper and lower case), numbers, and special characters.

- Passphrases: Use passphrases rather than passwords.

- Acronyms: Use the first letters of a common phrase. "To be or not to be" becomes "2B0n2b"

- Password length: Use 8 - 14 characters for standard user passwords. 

- Account lockouts: Set lockouts for failed login attempts

- Use MFA

- Audit passwords: Test passwords with password auditing tools

- Privileged accounts: Change the passwords of privileged accounts when an IT employee leaves the company.

- If your password policy is too long or too strict, users will write down their passwords  

Do not's guidelines 

- Do not use personally recognizable values, such as birth dates or names.

- Do not use common words found in the dictionary. 

- Do not use combinations of adjacent keyboard keys, such as 1234 or qwerty 

- Do not use the same password on multiple sites or for work and home accounts. 

There are many threats to user passwords. Again, this is a fact that users often don't accept. They simply don't believe that their passwords or identities are essential enough to be of interest to hackers.

Hackers will not always use technology to defeat passwords. They will also use social engineering. Social engineering manipulates people into giving up confidential information that they would not normally expose.  For example, have you ever seen the quizzes on social media that say something like "let's compare notes!"

Here are some common password attacks

- Dictionary attacks: Software that encrypts ad attempts to use simple or common dictionary words or words that are easily associated with you personally (such as birth dates)

- Brute force attacks: Attempts to use random strings of characters. 

- Password stuffing: The use of authentication credentials from one site against other sites. This vulnerability works because users often use the same name/password combinations with multiple sites. 

Password attacks start with word lists, common words or strings of text that contain potential passwords. However, these word lists can be edited to add information the attacker has explicitly learned about the target (birth date, family, and more). Such edits significantly increase the efficiency of the attack. 

You can manage password auditing by using the available password cracking utilities, such as Cain and Able, John the Ripper, Rainbow Crack, and others. Some of these tools are specific to Windows or Linux. You can place password hashes into the tools and let them attempt to crack the passwords. 

The best place to begin might be to download the Kali Linux distribution, which comes with a great many security tools preinstalled. You can run Kali in a VM, and there are many tutorials online for it. 

# Enforcing Password Policies 
Both Windows and Linux provide ways to enforce your organization's password policies. Windows relies on local security policies, while Linux uses Pluggable Authentication Modules (PAM). 

Microsoft Windows Server has multiple methods for managing passwords. First, you can configure password policies for local user accounts. Second, you can set password policies that apply to all user accounts in the AD domain. Finally, you can use Fine-Grained Password Policies to manage passwords on a per-group basis in an AD environment. 

Local security policies, including password settings, apply only to the individual machine where they are configured. Locally managed settings are a challenge in business environments because they are set on each workstation or server manually. If you have 100 servers, you would have to configure the policies on each of them. This isn't time efficient of consistent.  

Active Directory (AD) uses Group Policy to configure thousands of different settings on the computers in the AD domain. Domain admins can use the Default Domain Policy to define a single password policy for all user accounts in the domain. 

Note: The interface in AD Group Policy for managing passwords is similar to that of the Local Security Policies. The primary difference is that the AD Group Policy settings apply to all users in the domain, and the Local Security Policy settings apply only to the users on that specific computer. 

Windows uses Fine-Grained Password policies to permit domain admins to configure different password policies for various AD users or global groups. For example, the Finance department may have a more stringent password policy than the Sales department. Fine Grained Password policies are not enforced through Group Policy. 

In the past, Linux systems used the /etc/login.defs file to define password settings. While this file usually still exists on modern Linux distributions, it is ignored in favor of the settings found in PAM. The PAM configuration file is edited to enforce password requirements.  

- Red Hat distros: The PAM configuration file can be found in /etc/pam.d/system-auth 

- Debian distros: The PAM configuration file can be found in /etc/pam.d/common-password 

For example, the PAM configuration file in Red Hat can be edited with the following information to define an eight-character password: authconfig --passminlen=8 --update 

Note: Depending on your Linux disribution, you may be able to test the quality of your password by using the pwscore command. 

# Multifactor Authentication 
One of the strongest ways to supplement authentication security is MFA. 

Initially, authentication consisted of three factors:

- What you know (password)

- What you have (token or smart card)

- Who you are (biometrics such as a fingerprint)

MFA consists of at least two of these authentication factors. Modern MFA implementations offer a great many additional options including the following: 

- Codes generated by apps

- USB or other storage devices

- Certificates 

- GPS location

- Codes sent to an email address or a text number 

- Facial recognition, retinal scans, fingerprints

- Personal security questions

- Time limitations for authentication codes

# Single Sign-on 
Single sign on permits authentication against a single authentication source, such as Microsoft AD, which is then accepted by other sources. 

For example, an employee authenticates at 8 am to AD. The employee then connects to a file server (which accepts AD authentication) and prints a document (the print server accepts the AD authentication). The user also connects to a Microsoft Exchange email server (which accepts the AD authentication). Finally, the user queries a Microsoft SQL Server database (which accepts the AD authentication). The user only had to enter their name and password once, and they were authorized to access a wide variety of resources. Without SSO, they would have to enter a name and password to use each service. 

# Access Controls 
One of the ways to manage security is to use segregation or separation of duties. For example, you could grant one administrator the ability to backup system data, and a different administrator the ability to restore system data. Such a separation helps with accountability.

With role-based access controls, the administrator defines specific roles and assigns these roles to users. When a user attempts to access a resource, their role determines their level of access.  

For example, a user account assigned to the Finance department will be configured with a finance label. The label is checked when the user attempts to access a resource. If the user's label reads something other than finance, access is denied. 

Rule-based access controls permit the admin to define a list of rues (for files and folders, these rules are permissions). When a user attempts to access a resource, rules determine their level of access.  

For example, to access a finance resource, such as a payroll application, the user may be required to be logged on to a workstation assigned to the Finance department. A connection from a Sales workstation would be refused. 

Scope-based access controls are commonly used with external applications to control their level of access to resources. Applications may be permitted to manage files, including backup, deduplication, and archiving functions. Users may be given a scope of access to permit the ability to view or modify content depending on the application scope. 

For example, applications that routinely scan directories may be limited to certain files. One such application is Microsoft's Data Deduplication feature. 

Permissions utilize the user's authenticated credentials. The user's credentials are then compared to ACLs or file properties that define a level of access for that identity. Access is controlled at the file level with local or standard permissions and at the network level with shared or NFS permissions. 

Windows local file and folder permissions are called NTFS permissions. Linux permissions are referred to as standard permissions. 

Windows NTFS permissions are an attribute of the files and folders. These permissions control access to the resource whether the user is logged in to the system locally or accessing it from across the network. NTFS permissions for a file or a folder can be assigned to as many users and group as you wish. 

Permissions can be granted to individual users, but it is usually more efficient to assign access to groups of users. Doing so is a Microsoft best practice. If a user is a member of multiple groups, the user's level of access to a file or folder will be the cumulative or most permissive of all the NTFS permissions assigned to the group. 

Windows uses Share permissions to control user access to network resources. these permissions control access to folders shared from network servers. Assuming that the user is granted access to the folder from across the network by the Share permissions, their access is controlled by the NTFS permissions. If a user is a member of multiple groups, their level of access is the cumulative or most permissive of all the Share permissions assigned to the group. 

If there is a conflict between the NTFS and Share permissions as to the user's level of access, Windows grants the least permissive of the two as the effective permissions. 

Linux permissions are applied to files and directories. You can assign permissions to three identities: one user (owner), one group, and everyone else (others). 

- u: This identity refers to user (sometimes referred to as owner)

- g: This identity refers to group 

- o: This identity refers to others (any ID that is not the user or the group)

There are three levels of access for Linux permissions: read, write, and execute.

Depending on the GUI your chosen Linux distro uses, you can set permissions in the files or folder's properties. At the command line, you will use the chmod command to configure permissions.

There are two methods for using chmod, absolute mode, and symbolic mode. Absolute mode uses octal values, and symbolic mode uses abbreviations 

- Read: This permission uses r abbreviation and 4 for octal value.

- Write: This permission uses w abbreviation and 2 for octal value. 

- Execute: This permission uses x abbreviation and 1 for octal value.

Absolute mode example 1: to grant the user rwx, the group rw, and others no access to file1.txt, issue the following command.: chmod 760 file1.txt

Absolute mode example 2: to grant user r, the group r, and all others no access to file1/txt, issue the following command: chmod 440 file1.txt 

Absolute mode example 3: to grant the user rw, the group read-only, and others read only to file1.txt, issue the following command: chmod 644 file1.txt

Symbolic mode example 1: To grant the user rwx, the group rw, and others no access to file1.txt, issue the following command: chmod u=rwx, g=rw, o= file1.txt 

Symbolic mode example 2: To grant the user r, the group r, and others no access to file1.txt, issue the following command: chmod ug=r, o= file1.txt 

Symbolic mode example 3: To grant the user rw, the group read-only, and others read-only to file1.txt, issue the following command: chmod u=rw, go=r file1.txt

Note: Linux also uses Access Control Lists (ACLs) to manage permissions for multiple users and groups to access files and directories. 

Linux directories are exported, or made available on the network, by using NFS. You can configure network access by using the /etc/exports file. Users who are allowed to connect to the directory via NFS must still satisfy the standard Linux permissions, too.  

# Account Auditing 
You can also view system log files to discover user activity and login attempts (successful and failed). Log files will also display information about deleted user accounts.

Windows Server can be configured for file auditing. This auditing logs attempted access to specified folders and files and whether the access was successful or not. A folder containing confidential Human Resources files can be audited. Successful access by HR department members is logged, but so are failed access attempts by non-HR department members

One challenging aspect of user management is group membership. You can grant access to files and folders based on group membership. It is essential to carefully control group membership and periodically verify that the appropriate users are in the correct groups. 

For basic user auditing commands, it is easy to list the local users on both Windows and Linux servers. This list is useful to ensure that all accounts are legitimate and current. 

Use the following PowerShell cmdlet to audit the local users on a Windows server: get-localuser

Use the following command to audit the local users on Linux server: cat /etc/passwd 

Use the following PowerShell cmdlet to audit the Administrators group membership in Windows: Get-ADGroupMember -Identity Administrators 

Use the following commands to audit the wheel group membership in Linux: cat /etc/group | grep -i wheel 

getent group wheel 

You can outsource your password auditing to organizations that specialize in testing the quality of passwords. Outsourcing is much more cost effective if you attempt to audit AD user account passwords or review more than a few passwords. 

# Manage Server Functions 
Servers need different specifications and configurations depending on the role they play in the organization. Some roles emphasize various hardware subsystems more than others. It is essential to take this into account when specifying the server's hardware requirements.   

# Server Roles Requirements 
When it is time to stand up a new server, one of the earliest steps is to define the device's primary role. Depending on your company's service management or change management process, this has probably already been done for you.  

Recall that computers consist of four major subsystems: CPU, memory, storage, and networking. Evaluate performance with at least these four subsystems in mind. 

Note: It is possible that the server will play multiple roles. For example, services such as DNS and DHCP may be co located on the same box. 

The following points describe typical server roles and which of the four major subsystems they utilize the most heavily. 

- General Servers: The most fundamental servers on the network are file and print servers. File servers provide a centralized storage location for business data, making it easier to secure and backup. Print servers allow for shared print devices, which is far more cost effective than managing the devices per user. Web servers are also common. Basic websites consist of relatively small files and are straightforward to host. 

  - File: storage for user and business data files, requires a large amount of storage capacity, redundant storage, and fast storage IO. It also requires fast network connectivity. 

  - Print: Storage and management of print jobs during the printing process, requires adequate storage capacity, speed, and fast network connectivity. 

  - Web: host one or more web sites, requires redundant and efficient network connectivity. 

- Application Servers: host major network multiuser applications. For example, an organization might have a very large customer database or a company-wide collaboration solution. 

  - Database: stores database files and processes queries, requires a large amount of fast storage capacity, redundancy, and high availability. It also requires sufficient processor power to handle queries. It is not usually a good idea to co locate any other services on a database server. 

  - Application/Middleware: hosts middleware applications that may connect databases with web or client front-end applications. Requirements vary depending on use. 

  - Messaging/email: manages the transfer and storage of email within the organization and between the organization and the internet. It also requires redundant network connectivity and storage capacity. 

  - Network infrastructure: supports network functionality, including name resolution (DNS) and IP address management (DHCP). 

    - DNS requires reliable network connectivity and redundancy, it is one of the most critical services on your network. DNS is often co-located with Microsoft AD Domain Controllers (Microsoft's directory services role). 

    - DHCP is a very lightweight service, requiring little in the way of hardware resources. 

  - VPN: provides remote access to client computers that are physically outside of the business network but need secured access to internal data. VPN servers require redundant network connectivity. This role may be played by a dedicated network appliance rather than a traditional server. 

  - Collaboration: hosts sites where business units can collaborate on projects and initiatives, including document management, communications, and versioning. It requires sufficient storage for user data. 

  - VM hosts: servers whose sole purpose is to host VMs. These servers must have sufficient resources among all four of the major subsystems to support the role of the VMs deployed on them. VM hosts have a great deal of processing power, memory, redundant and fast storage, and redundant networking. Any of the other servers listed may be hosted as VMs on a VM host.

- Directory Services Servers: Directory services manage the authentication and storage of user and computer accounts. Directory services provide a centralized location for administrators to create, modify, or delete the accounts. Microsoft AD is an example of a directory services.  

  - Directory services: hosts an authentication database to verify the identity of client computers and end users on the network. When users log in, their name and password are checked, and any limitations or configurations are applied. Directory services require redundancy and efficient network connectivity. 

    - User account storage: stores and organizes user accounts, making account management easier for administrators and help desk technicians. Authenticates the identity of users attempting to log on to the network. For example, user passwords are verified. 

    - Computer account storage: stores and organizes computer accounts. Proves the identity of client, mobile, and server devices attempting to log on to the network. For example, Microsoft AD checks computer account passwords (in much the same way that it checks user account passwords).

Directory services may also provide configuration settings for client computers, depending on the identity of the authenticated user and the specific workstation. Microsoft AD uses Group Policy to provide configuration management based on the user and workstation identity. A computer in the Sales department, with a Sales user logged on, may be configured differently than a Marketing user's workstation. Configurations might include deployed applications, security settings, network configurations, or mapped network printers.  

# Storage Management 
Hardware performance has the most impact on your user's experience with the file server. Effective storage utilization requires fast HDDs, dedicated hardware controllers, and efficient network connectivity. 

Directory connectivity relies on the network infrastructure. Efficient network connectivity is critical for access to data. Most file servers make stored data available by sharing out folders/directories. Workstations use the network to connect to these directories. Even though server storage configuration is emphasized, it is dependent on network performance.

There are many tools to help manage storage effectively on servers. File servers, in particular, often need your attention. End users may not follow policies for data storage in home folders or department directories. Some services, such as databases, also perform more efficiently with specific configurations set. 

Basic file servers, such as those hosting user data, can be configured with quotas to control the storage capacity that individual users consume. Also, data can be compressed, ensuring that there is sufficient storage space on the server. Finally, data deduplication can be enabled to help reduce the amount of storage capacity consumed by redundant data. 

Depending on the needs of your users, you will also consider the appropriate file system. With Windows, this choice is limited to NTFS, or perhaps ReFS. On Linux systems, you will likely choose either the ext4 file system or XFS. The XFS file system is the default for RHEL, for example, and may provide significant performance and reliability improvements. 

Storage Management Example 1: One typical configuration is the separation of the OS and data storage to different physical drives (not different logical partitions that share the same physical drive). The idea is to separate IO competition between the OS and applications to different drives and busses. That is a common configuration on Windows systems. So a Windows Server would have the OS on the C: drive and user data on E: drive. 

Storage Management Example 2: A slightly more complex setup than the first example is to place the OS on a RAID 1 disk mirror. If one drive fails, the other still has the ability to run the OS. Data is placed on a RAID 5 disk striping with parity array, which makes more efficient use of storage space and provides fault tolerance. 

Storage Management Example 3: Linux servers may use a more complex storage scheme than Windows Servers. Several partitions may be used to store specific parts of the OS. Here are some of the Linux directories that may be stored on dedicated partitions:

- / -root of the filesystem
- /home -end-user home directories 
- /var -log files, web sites, print spool files 
- swap - storage space for virtual memory

# Virtual Memory 
RAM and HDDs are both storage locations. Servers typically have less RAM installed than HDD. RAM is a relatively limited storage area compared to HDDs. However, RAM is also very fast and easily accessible to the processors. Because both RAM and HDDs are storage, it is possible to use them to store the same information. Specifically, HDD storage space can be used as if it were RAM. This borrowed space is called virtual memory. 

If a server (or workstation) consumes all of its physical RAM, it borrows storage capacity from one or more HDDs. The upside to this feature is that the system has far more potential storage capacity for data it wants to store in RAM. The downside is that the HDD subsystem is substantially slower than RAM. 

Windows virtual memory is usually a dedicated file on the C: drive that is written to as if it were RAM. Linux can use a dedicated file, but it is more common to use a dedicated partition on the hard drive. 

If all the RAM's storage capacity is consumed, the system can move some data to the designated virtual memory location on the HDD (which frees up some space in RAM). If the system needs the data stored on the HDD, it can move it back and transfer some other data to the storage drive. 

The above process swaps data back and forth between RAM and the HDD. The data is moved in chunks called pages. Linux refers to the use of virtual memory as swapping, and Windows calls this process paging. 

Note: As a general rile, relying on virtual memory is bad. It indicates that the system does not have enough available RAM to manage its services. The real solution is to either increase the amount of RAM or decrease the server's workload. Virtual memory is a short term measure that keeps the server functioning until the underlying memory issue is resolved. 

A standard server configuration question is "How much virtual memory space should be available on the HDD?". In the past, virtual memory space recommendation were 1.5-2x the quantity of RAM (so a server with 16 GB of RAM would have 24-32 GB of virtual memory space available). However, this guideline is pretty outdated. Today's systems tend to have a great deal more available memory. Furthermore, virtual memory spaces varies a great deal depending on the anticipated need. Remember, you do not want virtual memory used at all, it is an indicator that your server doesn't have enough RAM for its workload, and it slows the system. 

Recommended virtual memory settings for Ubuntu Linux, consider setting the swap partition at the quantity of RAM + .5 GB. A system with 8 GB of RAM would have a swap partition of 8.5 GB 

( Recommendation for virtual memory for RHEL )
- 2 GB or less: recommended swap space (virtual memory) 2 x RAM

- 2-8 GB: Equal to RAM

- 8-64 GB: 4 GB or more 

Windows Server uses the page file to store system crash dump information, so it should be at least as large as RAM's quantity. You will need to use the Committed Bytes Performance Monitor counter when your system is in production to see how large the dump file might be and ensure that there is sufficient space for the dump file on the partition where the pagefile.sys file exists. 

Windows dynamically manages the pagefile.sys file for you and grows the file as needed to a predefined maximum size. It is usually best to let Windows manage the pagefile for you.  

Note: Some sysadmins will configure the initial size of the Windows pagefile.sys file to be the maximum allowed size of the file. The advantage of this trick is to keep Windows form having to dynamically grow the file. Instead, the file is already at its maximum size and ready for utilization. 

# Data Transfers
Data may be transferred on or off of your servers legitimately or illegitimately.

Legitimate transfers occur in many ways. File sharing, such as SMB or NFS, is probably the most common way. The FTP and HTTP are also ways of moving data on and off servers. Many of these methods permit data transfers between disparate OSs. For example, HTTP transfers usually occur between Linux webservers and Windows or macOS clients. 

At the command prompt, one of the most powerful Windows file transfer tools is Robocopy. It transfers entire directory trees, including permissions, attributes, and ownership. It is worth noting that Robocopy itself does not encrypt the contents of the file transfer. Robocopy syntax example: robocopy D:\data G:\information 

Where D:\data is the source and G:\information is the destination. 

Linux uses a tool named rsync to provide a similar file transfer process. One of the interesting attributes of rsync is that it may be configured to only transfer changed files within a directory tree, rather than all data, regardless of whether that data has changed. Rsync syntax example: rsync -azvh username@remoteserver:/archive /home 

Where /archive is the remote source and /home is the local destination

Linux also relies on scp to provide encrypted file transfers using SSH. The Linux command to copy a file is cp. Therefore, scp is secure copy. It uses the same encryption mechanism as SSH to guarantee file integrity and confidentiality. Scp syntax exmaple: scp username@remoteserver:foo.txt /local/archive 

Where foo.txt is the remote source and /local archive is the local destination

The WinSCP tool is commonly used to transfer files between Linux and Windows systems. WinSCP has an easy GUI and encrypts the contents of the file transfer. 

File transfers may also be illegitimate. For example, data exfiltration describes the content copied from a server in a security breach. The corresponding term, data infiltration, describes data transferred to a server. Data exfiltration examples:  

- Confidential HR files copied from the server to an attacker's laptop. 

- Ransomware delivered to a file server via file transfer. 

Data infiltration examples:

- Data uploaded from a remote workstation, such as images uploaded by a photographer to an FTP server

- Data replicated from a database. Such replication may be part of a data redundancy configuration. 

- Files uploaded from a user's workstation. The files were created while the laptop was disconnected from the network and need to be stored on file server. 

# Administrative Interfaces
Maintaining server functionality requires the ability to connect to the server and gather information. As you learned earlier, there are many ways of connecting to the server to issue commands or display information. 

- Console: This is a direct connection, where the sysadmin stands at the server using a keyboard and mouse directly connected to the device. Console connections include KVM connectivity. 

- Remote desktop: There are many ways of accessing the GUI on a remote device. Microsoft Windows uses RDP and the Remote Desktop application. Linux uses X Window forwarding and VNC, as well as RDP based connections

- SSH: This is a standard tool to connect to Linux servers and network devices. It is not commonly used with Windows, but it can be added. SSH is a secure method for remotely administering your servers. 

- Web interface: This may also manage Linux servers. For example, Linux Cockpit allows you to display and manage your Linux servers via a web browser. Such administration is therefore relatively universal, since the administrator only has to be working from a device that can run a web browser. SSL VPN protocols may be used to secure the connection. 

Microsoft provides many administrative consoles to manage services such as AD, DNS, and DHCP. These consoles may be added to Windows 10 admin workstations, allowing sysadmins to remotely connect to and configure Windows servers. These consoles are usually the best option for Windows server configuration. 

Windows admin may connect to remote servers by using Remote Desktop Service. This solution is easy in an entirely Windows network. The administrator uses a Windows client computer to remotely connect to Windows servers to make configuration changes. While SSH can be added to Windows computers, it is not native and therefore not usually the best choice. 

Linux servers rely on the SSH for remote connectivity. SSH services are almost always running on Linux services, and the SSH client is installed by default. SSH is secure and convenient, especially for Linux servers without a GUI. Remote desktop clients can be added to Linux workstations for connectivity to Windows servers. 

# Monitoring 
The purpose of baselining is to document a system's performance when it is fist brought online. Continuous monitoring after that allows sysadmins to understand how a server's performance changes as the demands on it change over time. Because of this, you will usually use the same performance monitoring criteria.

Microsoft Windows Server includes many performance monitoring utilities that give you real time or historical data. Sysadmins use these tools regularly to maintain the server and troubleshoot specific issues. 

Here are some Windows monitoring tools

- Task Manager: Real time display of running tasks, CPU, and memory load, network performance data. 

- Resource Monitor: Real time display broken down into the four major subsystems

- Reliability Monitor: Historical data documenting system crashes, application crashes, software installations, and updates, and system changes  

The primary monitoring tools in Windows Server are Performance Monitor and Event Viewer. 

Performance monitor tracks real time data, but it also records historical information for later analysis. Many categories can be tracked with Performance Monitor, and each category has many counters. It is easy to track too much information and become overwhelmed. Begin monitoring with the following counters:

- Processor: % Processor time

- Processor: % User time

- Memory: Pages/sec

- Network Interface: Transfers/sec

- Physical Disk: Transfers/sec

- Physical Disk: Average disk queue length 

Performance monitor can also be configured to alert administrators when specific thresholds are met. For example, a file server administrator might configure a server to send an alert when the data stored on the server's HDD exceeds 80% of the drive's capacity. 

Microsoft recommends that the Processor % Processor Time threshold should not exceed 80%. In other words, the processor should use less than 80% of its capacity. 

Disk drive performance is usually measured as IOPS. Four common Windows Performance Monitor counters for IOPS are the following. 

- Current disk queue length 

- Disk reads/sec

- Disk transfers/sec

- Disk writes/sec

If IOPS requirements are not met, service such as Microsoft SQL Server can report errors. Depending on the service, users might also notice performance problems. 

The Performance tab in Task Manager displays the system uptime. 

Windows Event Viewer logs system and application information, including security events, the status of services, and application events. Event Viewer has a practical filtering utility to help you gather exactly the information you need. Reviewing vent Viewer logs is a common task for both day to day system management and troubleshooting. 

Here are some of the logs of interests:

- Application: Logs for applications on the system

- Security: Logs for security and auditing information

- System: Logs for Windows related events 

For Linux monitoring, assuming that you are working in the bash shell in Linux, you can use several tools to display and monitor the system's performance. 

One of the most useful tools to monitor your Linux server is top. Top displays the processes on the system that are consuming the most CPU time and the most RAM. Top is dynamic and recalculates its information every few seconds. 

- To organize the data by the processes consuming the most processor time, select P

- To organize the data by the processes consuming the most memory, select M 

The sar utility displays system performance information. It can be configured to update regularly and to repeat itself a specific number of times. 

The syntax of the sar command is: sar (intervals) (repeats) 

Where intervals is the refresh rate and repeats is the number of times the tool refreshes. 

Example: sar - u 2 5 

Displays CPU utilization information, updating every two seconds, and repeating for a total of five times. Here are other options for the sar command. 

- S: Swap information 

- u: CPU information 

- r: Memory/RAM information 

- b: I/O disk information 

- n: Network information 

The uptime commands displays how long the system has been up, the current number of users, and the CPU load for the last one, five, and fifteen minutes. 

You have already seen information on monitoring storage in other lessons. You should recall that the df and du commands can display useful information about available and consumed storage capacity. 

- df: This command displays information about used and free space. Use the -h option to display the information in a more useable, human-readable format. 

- du: This command displays information about the quantity of storage space consumed by specific files and folders. Like df, you should add the -h option. 

Log files in Linux OSs are a great way to discover information about your server. Linux uses rsyslog to track system and application events. By default, Linux stores log files in the /var/log directory. Linux itself, services, and applications such as Apache all use in this location. 

Because log files record detailed server events, industry or governmental regulations may define how the logs are made available to systems administrators as well as auditors. 

Many log file management tools, such as rsyslog and Event Viewer, are capable of centralizing logs. Such centralization makes reporting much easier. 

Windows Server log files can be configured for a maximum size and further configured to overwrite the oldest events once that maximum size is reached. Many Windows administrators will manually rotate or backup log files before then. 

Linux sysadmins will use tools such as logrotate to automatically archived older log files, preventing them from being overwritten or deleted and also from ballooning to immense sizes if the server begins to experience issues. 

Log files may also be governed by retention rules that state how long the logs must be available. Depending on the business type, legal requirements may define your retention policies. Luckily, since older log files are probably not accessed frequently, they can be compressed, archived, and placed in offline storage. 

Log shipping refers to a process that is different from log forwarding or centralization. Log shipping is used with database servers such as MYSQL or Microsoft SQL Server. The goal is to provide increased database availability by ensuring a secondary database server has the same changes as a primary. 

With log shipping, changes to the primary database server that are recorded in the logs are mimicked on the secondary database server. If the primary server fails, the secondary is configured to take over with little to no downtime. 

# Configure Server Hardening 
Server administration best practices include the proper configuration of the server from a security perspective. This concept is known as hardening, and it applies to hardware, the server OS, and applications. 

# Hardware Hardening 
Hardening means to remove services and applications from the server that aren't needed and update the necessary software. You can break the hardening process down into components. 

Hardening begins with the physical server itself. First, disable any hardware components not needed by the system. Often, these settings are configured in the BIOS. These might include USB ports, devices, such as local DVD drives, or functionality, such as multiple NICs. These examples would help to prevent intruders from accessing the server locally or installing unauthorize software. 

The next step is to configure the server's boot order to bypass USB devices and DVDs, ensuring the server will only boot from its own internal HDDs or via a network service, such as PXE. 

Finally, configure a BIOS password. The BIOS configuration manages the ports and boot order, and so protecting those configurations with a password helps to maintain the server's security profile. 

Note: Device drivers allow the OS to understand how to work with a specific hardware device's features. 

# Operating System Hardening 
Recall that the concept behind hardening is to remove what isn't needed, keep the OS up to date, and change default settings. Server hardening is one of several layers of security to better protect your data and service. 

Server OSs may include certain services as part of the installation process by default. The role of that particular server, however, may not require those services. For example, an OS installation may include a web server service, which immediately makes the server available to host web sites. This is convenient if the server you're standing up is supposed to be a web server. However, if the device is supposed to be a file server instead, with no web services required, then the additional service leaves open a potential vulnerability. Hardening the server's OS means removing these types of services. 

A critical part of hardening OSs is to change default settings, which vary by OS and by version. Here are some general categories of defaults to consider:

Hardening includes controlling network access to the server. The firewall filters inbound and outbound traffic. By default, most firewalls deny all traffic, and then the administrator explicitly configures certain services or ports to be permitted through the firewall. 

Firewall configurations vary depending on the role of the server. Webservers, for instance, will typically permit inbound port 80 and port 443 connections, while DNS servers will permit port 53. 

- Default accounts should be managed. This may encompass disabling guest and administrative accounts. 

- Password requirements she be configured, and single sign on or MFA should be considered. 

- Servers are typically configured with a static IP address, and this IP address should be part of an isolated subnet. Most server OSs install with a dynamic IP address setting. 

- Automated updates need to point to your preferred update suite and not necessarily to the default update site. 

- Remote access settings for PowerShell, SSH, RDP, and other tools should be enabled or disabled according to your company's policies.

- Configure logging to manage log file sizes and rotation schedules. These settings may be subject to industry or legal requirements. 

- Remove Windows permissions for the Everyone group and use the Authenticated User group instead. 

- Enable data encryption such as Encrypting File System (EFS), BitLocker, and LUKS. 

# Application Hardening
As noted before, the server should only have the required applications installed on it. However, many applications are modular, and you may only be using a subset of the application's functionality. Either remove or disable its unused roles or features. 

For example, a database server running Microsoft SQL Server should only have the components of SQL Server required for its functionality, and the others should be removed or disabled. However, the SQL Server installation should be the latest supported version, and application patching must be managed.

Following the practice of the application hardening can be difficult. It requires that the sysadmin carefully examine the server's role and understands which components of the application are required for the environment. Application hardening checklists for web servers, database servers, file servers, and so forth will vary.  

# Host Security 
Many organizations also rely o host-based intrusion detection systems (HIDS) or host based intrusion prevention systems (HIPS) to identify or prevent unauthorized data access or system configuration changes. 

There are plenty of additional actions you can take as the sysadmin to secure your servers better antivirus and antimalware software should be installed. In many cases, these applications are already installed. For example, Windows Server includes antimalware software by default. 

# Patching 
Hardening relies heavily on patching at the firmware, OS, application, and device driver layers. Your organization needs a patch management process that includes identifying the necessary patches, downloading them, testing their functionality, approving their distribution, and finally deploying them to the impacted servers. 

Approach patching by considering the systems layers. Begin with firmware, or patching the hardware layer. Device drivers are also managed at this layer. Next, manage OS patching. Application patching comes after the OS. 

Firmware and device driver updates will typically describe any security or stability issues that they address. Vendors publish descriptions of the problems the update is designed to fix. 

OS vendor, such as Microsoft and Linux, release system updates regularly. These updates address security, performance, and stability issues that have been discovered and corrected. 

Note: Recall that one of the primary goals of security is availability. Ensure that patches don't have unintended consequences or downtime that might impact availability. 

Like firmware, device drivers, and OSs, applications also need to be kept current. Microsoft provides patches for both end-user applications, such as Microsoft Office, and larger applications, such as Microsoft SQL Server. These patches also need to be tested to ensure there are no unexpected functionality or feature changes. 

# Guidelines for Server Hardening 

- Hardening servers includes removing unneeded software, features, and services. It also includes using current and patched OSs and applications. 

- Carefully test device driver updates. 

- Patches should be tested and applied regularly. 

- Automate the patch management process. 

- Security includes availability, so make sure that patches do not interrupt services. 