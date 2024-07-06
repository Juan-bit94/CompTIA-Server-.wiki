# Introduction
Data security is one of the most important jobs of the sysadmin. You will view data security concepts and data security configurations. 

# Objectives 
- Understand data security concepts.

- Manage data security. 

- Troubleshoot data security.

# Understand Data Security Concepts 
Data security has a tangible impact on business practices and results. It is essential to understand the value of data, data security priorities, and the data lifecycle. Finally, you must determine the cost of security versus the risk of loss or replacement. 

# Business Impact of Data Security 
Data security begins with understanding the value of your organization's data, the data lifecycle, and the cost of security mitigation versus the loss of the data. It is difficult to protect organizational resources if you do not know their value or priority. 

One key aspect of security is that the organization must recognize and prioritize the value of its data. An organization that does not consciously value its data will have no reason to dedicate resources to that data. Once the organization deliberately decides that the information has value and perhaps even goes so far as to assign a monetary value, there is an incentive to manage that data from a security prospective. 

Data, from PII to research and development projects, is an essential part of businesses. Data goes through a lifecycle that is addressed by a data management policy. 

An organization uses a data management policy to govern data throughout its lifecycle. Aspect of this management include data creation (applications), internal data storage (file servers or database) external data storage (on premises vs off-site), data backup, data security (permissions, encryption), data policies (acceptable use), and data transmission (network encryption). 

Some aspects of the data management lifecycle may be dictated to your organization by government or industry regulations and standards. For example, the PCI DSS governs information security related to credit cards. If your company takes credit card payments, then it likely falls under these standards.   

Note: recall that security goals follow the CIA traid: confidentiality, integrity, and availability. When an organization values its data, it manages that data with those goals in mind. 

There may be pushback in some organizations against the value of data security. This cost may be measured in actual expenditures, on applications or redundant hardware, or in terms of resources and staff time. Most likely, it is measured in both. Regardless, it is a useful practice to compare the relative cost of proposed security measures against the cost of loss of access to the data or the exposure of data to unauthorized viewers. 

The first step is to identify the level of risk or likelihood that a threat will be executed against the organization. Next, estimate the cost of mitigating that risk. You might break the information down into the categories displayed in the table. 

Note: Exactly what the threats, risks, vulnerabilities, and associated costs are varies depending on the industry and the organization itself. 

# Data Encryption 
There are various ways in which data is vulnerable to abuse, including unauthorized access or distribution. Once aspect of data security is encryption. Data may be encrypted for several reasons, including confidentiality, integrity, and non repudiation. Data encryption is used when data is at rest (stored on a drive) or in transit on the network, or both. Finally, data is governed by retention policies that define how long data must be kept and at what point the data must be deleted. 

Encryption is the process of encoding data so that only those with the proper decryption key can access it. Those without the key cannot decrypt the data and access its contents. There are many different encryption algorithms available. Applications such as email clients and web browsers often integrate encryption solutions. 

It is important to note that there are three goals of encryption. When the word encryption is used, most people immediately equate it with confidentiality, or keeping something secret. While confidentiality is one goal of encryption, it is not the only possible goal.  

- Confidentiality: Making data available only to authorized users.

- Integrity: Ensuring that data has not changed unexpectedly.

- Non-repudiation: Ensuring that a particular transaction cannot be denied or renounced. 

Encryption data for confidentiality is pretty self evident. Data is encrypted such that only authorized users with the decryption key can view the data. Confidentiality provides privacy and is a common use of encryption.

Encrypting data for integrity provides a simple way of checking whether data has changed. For example, on a Linux server, you can run the command "md5sum file1.txt" to generate a hash result. If you run that some command on that some file in the future, you can compare the two hash results to determine whether the file has changed. 

Note: In Linux, the command to generate a hash is md5sum. Windows does not have a bult-in tool for generating hashes. 

Encrypting data may also result in non-repudiation, or making it impossible for someone to deny that an action occurred. For example, if your organization routinely uses encrypted email, all email messages are encrypted using the sender's private key. That key, by definition, is private and related only to that specific sender. Only that sender has access to that key. If you receive an encrypted email from that sender, you know that they are the only person who could have sent it. That sender cannot deny, or repudiate, the message. 

Administrators and applications use different encryption techniques depending on the required result and how the data is accessed. 

There are two different times when data encryption protects information: when the data is transit across the network or at rest on the drive. 

It is essential to understand that a great deal of network traffic on most internal networks and the internet is not encrypted for data confidentiality. Network traffic is relatively easy to intercept using packet sniffers (also known as packet analyzers or protocol analyzers). If the data payload is unencrypted, its contents can be read. 

Network communications can be encrypted for confidentiality. Here are some tools that provide encryption for network communications:

- SSH: used primarily for remote administration 

- HTTPS: secure, mainly used for encrypted web browsing 

- RDP: encrypts the remote desktop connection when used for remote administration with Windows Servers 

Data stored on a drive is not usually encrypted for confidentiality. Permissions protect the data in Linux and Windows. However, there are various methods for circumventing permissions. Data encryption adds another layer of security to data at rest by ensuring that only the authorized users processing the decryption key can access the data. 

There are two approaches to protecting data at rest: drive/partition encryption and file encryption. 

Drive encryption encrypts the entire drive (or designated partitions on it) during the shutdown process and decrypts the drive during the startup process. Such encryption protects the contents while the server is powered off. For example, if someone steals the drive, the data is encrypted. Individual files are encrypted when they are closed and decrypted when opened. Drive encryption, therefore, protects data from unauthorized access when the system is powered on.  

Examples of drive encryption:

- Microsoft BitLocker

- Linux LUKS (Linux Unified Key Setup)

Examples of file encryption:

- Microsoft Encrypting File System (EFS)

- TrueCrypt (Linux, Windows, macOS)

- 7Zip (Linux, Windows) 

- GnuPG (Linux)

By default, neither Linux nor Windows servers encrypt at the drive or file levels, so encrypting data at rest is something you, as the sysadmin, have to enable if you wish to use it.     

# Retention Policies 
Most organizations have a data management policy that governs the company's ability to secure, track, update, and store data. The data retention policy is a subset of that data management policy. 

Data retention policies are the company's standardized approach to keep data for a specific period and disposing that data once it expires. Data must be accessible to the appropriate users which requires planning. This planning may be relatively simple, like a particular folder hierarchy, or much more complex, like a full fledged document management system. 

Companies should retain data as long as required and no longer. Retaining data for longer than necessary incurs storage and management costs that do not contribute to the organization's business objectives. Document management systems label data with expiration dates and enforce those dates by archiving or deleting data that is no longer current. In some cases, legal, or regulatory requirements govern data retention policies.  

Businesses must be aware of electronically stored information (ESI). It has become increasingly difficult to keep track of where data might be stored: personal devices belonging to users, company-issued laptops, USB flash drives, servers, cloud-based storage, email (personal and professional), and text messages. In the context of subpoenas, knowledge of and ability to track such data is critical. 

Another aspect of data security is the physical storage location. Data stored on site can be carefully managed by systems administrators. The organization retains complete control over the data. This type of control requires that the on-site staff be fully knowledgeable to security best practices. In some cases, regulatory requirements might force organizations to retain data on site. 

Backup media may be stored off-site to protect the backups from incidents that occur on site, such as a building fire or flood. Relying on a separate physical location means that the organization gives up some control of its data and must rely on the storage location's expertise. 

The cloud is one interesting example of off-site storage. Storing data in the cloud, whether it be a relatively simple solution, such as Dropbox, or a more robust solution, such as Microsoft Azure or Amazon AWS, introduces other security concerns. Not only is your data stored off-site, but it is probably put in a shared storage implementation alongside other organization's data. Data management policies and regulatory requirements may govern cloud-based storage differently than on site storage. 

- On-site storage: Business retains control, and sysadmins must be security experts

- Off-site storage: Business gives up some control and relies on the security expertise of the remote storage staff. 

# Additional Data Security Measures 
You may also protect data from unauthorized access by restricting access to the servers where data is stored. UEFI/BIOS passwords add an additional layer of authentication to server. Boot loader password help to protect the server against unauthorized changes that might make data vulnerable. 

One fundamental way of managing data security is to ensure that system access is locked down. As you've seen elsewhere in the course, the system's BIOS or UEFI settings are protected by a password. 

Example: Your organization is concerned about data leaving the premises on USB flash drives. To mitigate this concern, USB ports on the servers are disabled in the BIOS settings. You configure a BIOS password to stop potential data thieves from re-enabling the USB ports in the BIOS and then copying data to USB flash drives. 

During the boot process, the BIOS configurations are enabled. The next phase in the start process is launching a boot loader to manage the actual startup of the installed OS. The boot loader contains many settings that impact security and data access. Sysadmins configure passwords to prevent unauthorized users from making changes to OS startup settings that might expose data to access. 

# Manage Data Security 
There are many risks to your server and its content. It is useful to categorize those risks and then to list possible mitigation strategies. 

Sometimes it is thought that risks to data can be eliminated. That's not really true. Rather, risks are mitigated. Mitigation is an effort to reduce the severity of a data loss event. Here are several kinds of risks along with possible mitigation techniques. 

- Hardware failure: Log analysis (SIEM), redundancy 

- Malware: Data monitoring, log analysis (SIEM)

- Data corruption; Data monitoring, backups

- Insider threats: Log analysis (SIEM), two person integrity, separation of roles, role rotation, regulatory constraints. 

- Data Loss Prevention (DLP): Data monitoring, two person integrity, regulatory constraints, data retention. 

- Unwanted duplication (theft): Log analysis (SIEM), data monitoring, two person integrity, regulatory constraints, data retention. 

- Unwanted publication (theft): Log analysis (SIEM), data monitoring, two person integrity, regulatory constraints, data retention. 

- Unwanted access (backdoor, social engineering): Log analysis (SIEM), two person integrity.

- Breach: Log analysis (SIEM), data monitoring, regulatory constraints, data retention. 

Notice that several mitigation strategies cover multiple types of risks. That indicates that these strategies are particularly useful to you. For example, log file analysis with a robust SIEM solution is a critical security strategy. It is also common for compliance with industry regulations and legal constraints to be listed. 

Two person integrity methods help to mitigate various threats to data. The method relies on at least two entities to agree to decrypt data (or conduct other activities). This form of mitigation supports role separation. Adding role rotation further strengthens security. By separating roles, perpetrators must work together to have access to vulnerable data. Such collusion is far less likely to be successful.

In some data integrity and confidentiality scenarios, encrypted data can be decrypted by a golden key with the ability to decrypt all data within the environment. Think of this like a master key that can open all physical locks in a building. For additional security, split encryption keys can be put in place that require two encryption key holders to combine keys to decrypt data.  

Industry regulations, including the management of PII and the PCI DSS requirements, may involve some additional research on the part of the security team and the legal department. Government regulations may also impact your mitigation strategies. The Untied Sates federal government may have additional regulations and constraints that govern your particular industry. 

Note: CSPs often certify their services as PCI compliant. This certification is a useful fact when choosing a cloud solution. It makes management easier because the CSP handles this compliance for you. 

One of the biggest concerns for security incidents is the exposure for PII. Identity theft is a common cybercrime and when a company's systems are exploited, PII is one of the primary targets. The information could be that of employees or customers(or both). The NIST includes the following data as part of or associated with PII:

- National identification number (Social Security)

- Bank account numbers

- Passport number

- Driver's license number 

- Name and so on. 

Accidental disclosure of this information may constitute a crime or breach of contract. 

# Troubleshoot Data Security 
There are some standard techniques and practices for common troubleshooting situations. Sysadmins often see problems in the following areas.

- Network connectivity

- Connectivity to online resources, such as shared folder

- Misconfigured services, permissions, ports, and applications

- Data loss and data integrity

- Firewall misconfiguration, including open ports

- Antivirus and antimalware application misconfiguration 

# General Troubleshooting
Consider resource access, server configurations, and services when troubleshooting common issues. 

Many help desk tickets and user complaints center around access to resources. Frequently, these issues are tied to permissions. In Windows, file access is managed by NTFS permissions and by Share permissions when accessing the file from across the network. In Linux, file access is controlled by standard permissions and by NFS permissions when accessing the data from across the network. Ensuring these permissions are set correctly eases many user frustrations and provides users access to the files that they need. Viruses and other malware also impact the ability of users to access resources.   

Note: When configuring permissions, remember the principle of least privilege, which states that users should be granted as little access as possible while still being able to do their jobs. 

Recall that Windows uses Group Policy at the local and domain levels to manage workstation and server configurations centrally. Misconfigured Group Policy settings impact firewalls, services, applications, anti-malware, and other data loss prevention configurations. 

Misconfigured firewall settings may cause users to be unable to access network resources. For example, an internal web site might be made available to users to manage time off requests, but if the local host based firewall on the web server does not permit port 80/443 connections, then users will not be able to access the resource. 

Firewalls may also be configured to be too open ports that are unused and should be closed expose servers to unauthorized access. Most firewalls default to closing all or most ports and requiring administrators to specifically open desired ports.

Services enabled or disable additional functionality on the server. Security hardening includes disabling all services not required on the server. A service misconfiguration that disables an essential service limits the server's functionality. 

The services console manages Windows services. Linux services are usually managed from the command line, often by using the systemctl command. For example, to start the SSH daemon (service), the command syntax is "systemctl start sshd"   

Orphan (zombie) and rouge processes may interfere with the proper execution of new processes and consume system resources that otherwise would be dedicated to current processes. These processes can be detected in Linux by tools such as sar and top. 

Here are common concerns and the possible causes:

- File integrity: Misconfigured permissions, viruses, malware

- Improper privilege escalation (excessive access): Misconfigured local/group policy settings, misconfigured permissions

- Applications won't load: Misconfigured services, misconfigured anti-malware, misconfigured local/group policy settings, misconfigured permissions, zombie/orphan process. 

- Cannot access network shares: Misconfigured services, misconfigured anti-malware, misconfigured local/group policy settings, misconfigured permissions, misconfigured data loss prevention tools, misconfigured intrusion detection systems. 

- Unable to open files: Misconfigured services, misconfigured anti-malware, misconfigured local/group policy settings, misconfigured permissions, misconfigured data loss prevention tools, misconfigured intrusion detection systems. 

# Troubleshooting Tools and Their Uses 
Knowing when to use the tools at your disposal is one of the most useful skills you can develop. There are so many tools, built in and third party, that it can be challenging to know when to use what. Of course, the available tools vary depending on whether you're using Linux or Windows servers (or both). 

Using troubleshooting tools"

- Port scanners: Ensure firewalls and services are configured correctly

- Packet sniffers: Ensure firewalls are configured correctly 

- Telnet clients: Ensure firewalls and services are configured correctly

- Anti-malware: Ensure servers are free of malware

- Antivirus: Ensure servers are free of viruses

- File integrity (checksums, monitoring, detection, enforcement): Ensure files have not changed unexpectedly

- User access controls (SELinux, User Account Control (UAC)): Ensure proper privilege escalation, ensure file access 

- Service management tools (systemctl, Service console): Ensure service configuration, manage rogue processes and services

- Group Policy console, gpresult: Ensure local/group policies are configured correctly  

