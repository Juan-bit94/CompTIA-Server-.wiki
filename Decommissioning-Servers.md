# Introduction 
Removing servers from the network must be accomplished in a deliberate way. Sysadmins must ensure the server is no longer supporting services in use, whether those services have been migrated to another physical server, a virtual server, the cloud, or retirement. This lesson covers the decommissioning process. 

# Objectives
 
- Removal procedures, including documentation 

- Media destruction 

- Recycling 

# Decommission servers 
Decommissioning processes are more involved than one might anticipate. The processes are not complex, but they play an important tole in making sure threat the business's inventory is properly accounted for.  

Removal plans are often governed by change management and integrated into the standard policies and procedures for the organization. While servers are the focus of this decommissioning lesson, cable remediation and component recycling are also covered. 

# Decommissioning Policies 
Most organizations have server decommissioning policies. The decommissioning project is likely to be categorized under change management. These policies cover service management, non-utilization, documentation updates, media retention and destruction, and recycling. 

There are several steps for decommissioning a server. These steps vary by organization and the regulations that govern the organization. However there are some general tasks to be aware of. 

The owners of the services hosted on the server must be notified. The services themselves may be retired, moved to a different server, or migrated to the cloud. The allocation of the services must be verified before the original server can be removed from the network. 

Once the services are removed or migrated, place the server in an offline state. The change management program typically defines a time during which the server and its data are preserved but inaccessible to clients. This trial period ensures that there were no unexpected clients or services that still rely on the retiring server. 

Note: It is possible to migrate the physical server you are decommissioning to a VM. The VM files (including data) can be easily archived and brought back online if necessary. 

Don't forget the importance of notifying users regarding the status of the service. Finally, a designated end-of-service data is defined. At this point, the server is removed entirely and assumed to no longer be necessary. Resources are removed from it (such as technical support personnel). 

Document the decommissioning process itself. Again, it's likely that your change management process accounts for and provides the decommissioning documentation. The organization's overall documentation must also be updated. For example, amend the IT service catalog to acknowledge that the server is no longer available. Management software, such as AD, SCCM, and centralized log file services, also needs to be updated. 

For example, your organization uses centralized Windows Server log files through Event Viewer. Over a year, you decommission five servers. It would be disruptive to have continual alert messages logged for the apparently missing servers. 

The documentation process includes inventory management procedures. Most IT resources have an asset management tag that is used to track the server throughout its lifecycle. The asset is marked as decommissioned at the end of the process. 

Note: on many servers, you can place asset tag numbers in the system BIOS. 

A decommissioning process should be integrated into company policies and procedures. Milestones such as service migration, end-user notification, documentation updates, and support procedure updates are clearly outlined in such a document. 

There are many methods to ensure that a service is no longer accessed on a server scheduled for decommissioning. One of the easiest approaches is to examine the log files for connections created to the server and what resources are consumed. Packet sniffing utilities such as Nmap or tcpdump, also help identify network connection attempts addressed to the server. You can query service owners and service consumers to discover whether they connect to the server. 

# Media Destruction 
Data stored on HDDs (and other forms of permanent storage media) represents a major security risk during the decommissioning process. If the data is not effectively removed and the drive ends up in the hands of unauthorized persons, confidential company information may be exposed. This is a common and a very serious concern. 

The process of properly disposing of HDDs and the data stored on them is sanitization. HDDs may be logically wiped by using software processes, such as reformatting or zeroing. These processes are not particularly effective. Those with the knowledge and computer forensics tools at their disposal can recover a lot of data from a drive that's been overwritten. 

Note: Recall that deleting a file does not remove it from the drive: it merely marks the file's location as available for future writes if needed. 

The physical destruction of drives is a more reliable approach to protecting your organization's stored data. 

- Degaussing: Magnetically destroys stored data, highly reliable

- Shredding: Physically destroys the drive, reliable 

- Crushing/drilling: Physically damages the drive, somewhat reliable

- Incineration: Physically destroys the drive, highly reliable 

It is worth noting that for the risk of data exposure to be adequately mitigated, the drives must be secured during transport to any destruction or disposal facilities. 

As you observed during the backup/restore portion of the course, backup media must be carefully managed, rotated, and secured. The backup media is governed by a retention policy that defines how long backup jobs must be maintained and how that content is secured. Industry regulation and legal requirements inform this retention policy. 

# Cable Remediation 
Another aspect of decommissioning is removing necessary network and power cables. These resources can be recycled. In addition, removing them helps to ensure that proper cabling is in use and physical security is maintained. 

Cable management was discussed earlier in the course. During the decommissioning process, however, there are additional network media considerations. One concern is abandoned network cable that was not removed by previous tenants of the space that your organization is leasing. This cable leads to confusing about what media is yours and what was left behind by another organization. Using abandoned media leads to issues with reliability, security, and network performance. 

Cable remediation does not just cover the removal of existing media. It also ensures that cabling is properly routed near electronics, HVAC, and sprinkler systems that also exist in the ceiling. These requirements may be defined in building codes that your organization is required to satisfy. In addition, many fire codes require plenum cable to protect people from toxic gasses during a fire. 

Server rooms have unique power requirements compared to most other parts of the facility. Data centers have even more concerns. Power must be clean (a very steady current). Often, for reliability, your organization will have two electrical circuits for the server room. A certified professional electrician should perform all electrical installations and upgrades.  

# Electronics Recycling and Repurposing 
So once your server is out of completely out of your network, what do you physically do with it?

One way to dispose of older hardware resources is by repurposing them elsewhere in your organization. 

- Server: Location for testing disaster restoral procedures, training center devices, updates-testing box, print server for a small branch office location

- Laptop: Crash cart computer

- Network devices: Training center devices. 