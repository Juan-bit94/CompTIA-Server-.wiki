# Introduction 
Frequently, service and data availability are functions of redundancy. That redundancy may entail duplication of data, such as with backups, or duplication of servers, such a with clustering, or even duplication of locations, such as with disaster recovery sites. Each of these strategies also has a corresponding recovery method that must be properly planned and tested. 

# Objectives 
- Manage data backup and restore

- Mange high availability 

- Manage disaster recovery 

# Manage Data Backup and Restore 
There are many reasons to regularly backup data on computers. Users may inadvertently delete or alter data, or storage devices could fail. Incidents on larger scale, such as a fire or a flood, might cause damage to the physical building. Additionally, industry regulations may require that you retain data for a specific length of time. 

# Managing Backups and Restores 
Managing backups is a balance between the time the backup job takes and the time the restoral process takes. There are several backup types and backup strategies that are used to properly manage data backup and recovery. Backup strategies also very depending on whether a physical server or a VM is used. 

Full Backups are a complete backup of the system. They often take a relatively long time, especially when there is a lot of data on the server. The restoral process is relatively quick because only one backup job needs to be used. 

Synthetic full backups are backup jobs created by combining the most recent full backup and the subsequent incremental backups. The result is a single aggregated backup job. Synthetic full backups are not generated directly from the original data but instead assembled from other backup jobs. 

An incremental backup is a backup of changes since a specified marker (usually a full backup) and resets the archive bit. Backups are quicker than differentials, but the restoral process is slower (must use each backup job after the full). 

Backup of changes since a specified marker (usually a full backup), without resetting the archive bit. Differential backups are slower as the week progresses, but restorals are faster (must only use two backup jobs to accomplish the restoral). 

Continuous Data Protection (CDP) means an immediate backup of all changes to the data. 

Near CDP means incremental backups at a specified frequent interval, such as every 15 minutes. 

A snapshot is a read-only copy of data at a specific point in time. Snapshots are often used with VMs and some services, such as AD and Microsoft Exchange. Snapshots are usually most useful for retaining system settings. Snapshots may also be referred to as images (and images are often used for system deployments, rather than data protection). 

Archives are not precisely the same thing as backups. The archives retain data for long periods and are optimized for storage space efficiency. While backups are used for data protection, archives are used for long-term data retention for legal or regulatory purposes. Archives often contain data the company must keep but is not likely to actually reference. 

Typical backup programs require files to be closed and static to capture their state. In some cases, closing all files may not be possible. Some organizations are 24 x 7, meaning there is always some data being accessed. Other services, such as databases, contain critical information that needs to be backed up without closing the files that make up the database (which would render it inaccessible during the backup process). Special backup programs exist for resources such as email and database services. 

System state backups duplicate the essential OS configurations. These configurations can then be quickly restored to the same machine in the event of corrupted system files or misconfigurations. System state backups are small and fast because they do not include the entire drive or user data. 

File-level backups protect user data, application configuration files, and more. They are often scheduled much more frequently than system-state backups, because regular data changes often and system configurations change less often. 

# Backup Frequency 
The frequency of backup jobs, and the type of jobs run during a given backup event, varies based on several criteria. The first question is, "How much data is your organization willing to lose?" The initial response  should be done. That's not very realistic, however, as CDP backups are costly. A balance is found between cost, the time needed for a backup, and the time required for a restoral. 

- Full backup type: Slow backup, fast restore

- Full + Incremental backup type: Fast backup, slow restore (compared to Full + Differential)

- Full + Differential backup type: Slow backup, fast restore (compared to Full + Incremental) 

Note: The terms fast and slow in this discussion are relative. The actual speeds vary by the amount of data, the backup media type and related hardware, and the server storage hardware's performance. 

Examples of Backup Schemes

- Option1: Saturday night--Full, Sunday-Friday--Incrementals 

- Option2: Saturday night--Full, Sunday-Friday--Differentials 

An organization chooses Option 1 for its file servers if it does not anticipate the need to do many restorals, because of reliable hardware, and access to the data stored on the file servers is not mission critical. The organization values fast backups. 

An organization chooses Option 2 for its file servers if it values fast restorals over fast backup jobs because the data on the file servers is mission critical 

Common Incremental examples:

- Full backup is done at the first of the month. 

- Incremental to the previous Friday done each weekday--catches all files changed since that Friday. Wednesday's tape has changed files since the previous Friday. 

- Incremental to the first of the month is done on each Friday. Catches changes since the first of the month--all changes made during the month to that Friday. 

# Backup Media Types 
Backup jobs can be written to tape cartridges. Tapes often have a good cost to capacity ratio, have excellent long term archive ability, and are easy to move and store. Many backup providers also suggest writing backup jobs to disk. Disks also have very beneficial attributes. For example, they are quite fast (for both backup and restore), are often easy to move and store, and are efficient for general backup use (as recovery points, rather than long term archive media).

In addition to tape and disk backup media, there are also many cloud based backup solutions. Cloud backups have many advantages, as well. For example, the initial investment in media and tape or disk drive devices is small. Cloud based storage is easy to expand and easy to maintain. 

A different way to consider the cloud versus tape/disk discussion is this: Does your organization want to maintain the backup infrastructure (manage your own tapes/disks), or does it want someone else to do it (CSP)? That's the whole premise of cloud services. In this case, you're looking at Backup and Restore as a Service (which is really SaaS).

Backup Media Types Considerations

- Disk and tape solutions are likely to have a higher initial cost in media and tape drives than cloud solutions are. 

- Cloud solutions introduce your internet connection as a variable when determining speed.

- Cloud solutions are likely to be much more future proof than tape solutions. 

- Cloud backups are globally accessible, and you won't have to manage off site storage. 

- Your organization physically secures disk and tape solutions. 

- Disk and tape solutions allow your organization to retain full control of all data. 

Some backup products write to paper. These products translate data to codes, similar to QR codes, and then print them to paper. The code is reread by the application to convert the information back to your data. Typically, acid-free paper, and high quality ink are used to ensure longevity. Paper based backups are an interesting option. Paper is durable for long periods of time and may be more future proof than disk drives or tapes. Think of it this way- will your organization be able to recover data from SATA HDDs 20 years from now?

# Media Rotation 
Backup media may need to be rotated to make more efficient use of storage capacity when preserving data for long term access. There are many methods of rotating media. 

Fist-In, First-Out (FIFO) is the most straightforward backup scheme. The organization decides how many days of backups are required, and that is the number of tapes (or drives) used. When the next tape is put into the tape drive for a backup job, the oldest tape is used. 

For example, you are constructing a backup media rotation. The company has determined that backups are available for 14 days, so 14 tapes are used. Tonight's backup job will use the tape with the oldest backup file on it. The same criteria are selected for tomorrow night's backup job. 

The Grandfather-Father-Son scheme labels the backup tapes in generations. Sons are the most recent backups, and grandfathers are the oldest. As time passes, a backup job gets older and older relative to the date when the job occurred. 

Full backups are done weekly, and incremental backups occur daily. Full backups are also done monthly (last day of the month). The weekly fulls are fathers, the daily incremental are sons, and the monthly fulls are grandfathers. There is a dedicated set of tapes for each role. In other words, there are 12 tapes labeled by month and dedicated to the grandfather role. There are four (or five, for long months) tapes labeled and dedicated to the father role.

The Tower of Hanoi method is based on the Hanoi puzzle. It is designed to optimize backup media rotations. It uses three backup sets that are rotated regularly. It allows for the recovery of older information but is not as efficient for the restoral of recent information. It is an effective archiving scheme.  

# Backup Validation 
Backup validation ensures that you're actually backing up what you think you're backing up and that the backed up data can be restored as expected. One way of testing this to actual perform restorals. VMs are handy for this. Spin up a virtual server, restore the data, and delete the VM after the data is validated. Testing restoral procedures is also a good exercise to prove that you are comfortable with the restore process. 

Backup validation equipment, therefore, can be very simple. VMs, whether hosted on premises or in the cloud are quick and cheap. Log files can help pinpoint failed or partial backup attempts. Testing backups regularly will verify that they are complete, recoverable, and reliable. Few organizations tend to test their backups regularly, but conventional wisdom indicates that they should. 

# Restoring Data 
Backing up data is useless without the ability to restore it. There are many ways of restoring data. Restore processes might occur due to data loss or corruption or to test the efficiency and effectiveness of backup jobs. Restore processes also validate the storage media. 

Many enterprise class backup utilities index backup jobs, allowing you to recover your data more accurately. Backup schemes such as grandfather-father-son or Tower of Hanoi are complex, and you need to be able to restore the correct version of the data as efficiently as possible. 

Many backup solutions implement an entire workflow for managing your backup processes. This workflow helps with media rotation, backup frequency, backup validation and resting, and indexing. The backup infrastructure is a critical system in your environment. 

# Restore Methods
When restoring data, whether in a recovery process from an incident or during testing, carefully consider where you'll restore the data to. One consideration is security, the restoral destination must be secure, since it will have a full copy of the backed up data. You may specify different restore locations, depending on your needs. 

In the case of an actual incident, you may recover data back to its original location, overwriting whatever data currently resides there. For example, you may be rolling data back to a known point in time or setting a server back to an original configuration (overwrite). 

You may wish to restore data to the original production server without overwriting the existing data on that server. One of the reasons for this type of restoral is that you need to compare the backed up versions of the files against those currently residing on the production server (side by side). 

In the restore program, specify a alternate location path to define where to restore the data. This is a great option when testing to ensure that the backup jobs are working as intended and that you know the recovery procedure. In a test scenario, the production server is still up and in use, so you need to restore data to another location. VMs are often great targets for alternate location restorals for testing.

# Manage High Availability 
Availability is a critical aspect of the sysadmin's job. Many systems rely on various high availability practices to ensure their services are accessible. Server clusters and NIC teaming are two examples of such practices. Both approaches provide redundancy as a way of guaranteeing availability. Server clusters consist of at least two servers, allowing services to continue even if one device fails. NIC teaming associates network adapters together, providing redundancy and aggregated bandwidth.  

# High Availability 
High availability keeps services accessible to users in the event of hardware failures, OS or application issues, or network outages. Availability is measured by a common system. This section covers server clusters and NIC teaming.

Availability is often measured as the percentage of uptime expected per year. Almost always, this measurement begins with two nines or 99% uptime. Often SLA will expect five nines or 99.999% uptime.  

# Server Clusters
Server clusters are a group of two or more integrated servers and often use the same data storage source. Each cluster member is referred to as a "node" and all of the nodes are all configured the same way. Each node does the same tasks as the other nodes. Each server is an independent device within the cluster. A cluster of servers is treated as a single entity by clients, and their network identity is a single IP address. 

The purpose behind server clusters is to provide high availability of services and data, scalability and load balancing. 

Consider the following example: You have a web site hosting critical customer data. A BIA determined that if the website becomes unavailable, there will be severe consequences for the organization. As the sysadmin, you decide to create a two node cluster of web servers. The two servers each host duplicate copies of the files that make up the web site. If one server fails, the other server is configured to automatically and immediately take over. Since both nodes share the same IP address, there is no interruption or reconfiguration necessary. Also, if you need to take the servers down for maintenance, you can do so one at a time, allowing the site to remain available during patching or upgrade procedures. 

Note: Failover clusters are different from load balancing clusters. Load balancing distributes the workload across functioning servers. Failover clusters provide fault tolerance. The two cluster mechanisms are not necessarily mixed. 

The goal of server clusters is high availability. The cluster nodes are redundant servers, ensuring the server services are always available. But what about the connection between the cluster and the client computers? You must also consider the connection between the cluster servers and their data source. The cluster implementation must include redundancy in these areas. 

For network redundancy, the two cluster nodes must be able to communicate with each other. This communication occurs over an IP network connection. 

In older clustering schemes, multiple network connections were configured directly between the nodes as a dedicated heartbeat network connection. The purpose of these two connections was to carry the cluster heartbeat and other cluster specific traffic while avoiding a single point of failure. With modern failover clusters, Microsoft now recommends using the production network as the heartbeat and cluster communication path. 

The heartbeat's primary purpose is to confirm the status of the other nodes(s) in the cluster. It is a signal passed back and forth between the nodes that confirms to each node that the other node is still up and running. If one node does not receive a heartbeat signal from the other within a specified period, it assumes the other node has failed and acts accordingly. 

Note: While the heartbeat does not actually use IP ping packets, it may be useful to think of the heartbeat signal like a continuous ping that ensures network communications. 

# Types of Server Clusters 
There are many server cluster variations. Common differences include the number of participating nodes, whether or not a node is active during normal operations, and how a cluster determines normal activities. 

There are two configuration types for clusters: active-active and active-passive. 

Active-active clusters use a load balancer device to distribute server requests between the nodes. This design provides high availability and also increases performance. The load balancer distributes the workload among the cluster nodes. 

Active-passive clusters provide only high availability and not load balancing. All requests go to the active server. If that node fails, however, the requests go to the second server. As an administrator, you configure the cluster as active-active or active-passive depending on the design and requirements. 

When you research server clustering, you frequently hear the terms failover and failback. Failover refers to the failure of the active service provider node and passive node's taking over of its responsibilities. At that point, the server that was the passive node becomes the active node. It services clients and handles the cluster's duties. Once the original active node returns to service, you may set it to act as the new passive node, or you may shift the services back to it, causing it to take back its active node role and relegating the formerly passive server to its original role. The term failback refers to the service returning to the original active node. 

# Patching Failover Clusters 
Patching clusters is a far more complicated process than patching standalone servers. Because the cluster exists to provide continuous service (high availability), administrators must be cautious not to bring down the entire cluster during the patching process. Consider resource issues. 

The process to patch cluster nodes is to bring down one node at a time for patching (and the subsequent reboot) and then return it to service. This process is accomplished for each cluster member, never bringing down all of the nodes simultaneously. It is not usually realistic to manage this process manually. Services such as Microsoft SCCM and Microsoft Cluster Aware Updating can automate the process. 

Note: To add to the complexity of cluster management in general, and patching specifically, consider the following scenario: you have a failover cluster consisting of two physical servers configured as active-passive. Each server hosts a failover cluster consisting of two VMs. In other words, the two physical host servers are configured in a cluster to ensure high availability for the VMs that they are hosting. In turn, those VMs are configured in a cluster to ensure high availability for the services hosted on the VMs. Managing this structure gets complex in a hurry. 

# Fault Tolerance 
Redundancy may occur in many areas. With failover clustering, the entire server and its services are redundant. Component redundancy is within the server or network. For example, a single server may have multiple NICs or multiple power supplies. 

Server redundancy may be automated, as in failover clusters, manual. Manual redundancy means that your organization maintains a separate server, configured identically to an essential server, that remains offline. It is brought online immediately should the primary fail. In this case, it is very similar to an active-passive failover cluster, but without the actual failover management software. 

Note: Server-level redundancy is a much more cost-effective proposition with VMs. Because the VM does not contain dedicated hardware, it is really just consuming HDD space, and nothing else, until it is needed. 

Component redundancy refers to server hardware. As noted earlier n the book, many servers ship with redundant components, including power supplies and NICs. It is also important to have replacement components available on hand for server components. 

# Load Balancing 
In many cases, servers hosting popular services would be overwhelmed by demand. Web servers, for example, might have hundreds or thousands of connections at any given time. A single server would not be able to handle that many connections. Load balancers do precisely what their name suggests: they balance inbound client connections across two or more servers. 

Load balancers may be hardware or software driven. 

- Hardware load balancer: network appliance that distributes a workload across servers. It resides between the client computers and the servers. 

- Software load balancer: installed directly on the servers. 

There are many scheduling types of load balancers. Three of them are round robin, most recently used, and weighted scheduling. 

- Round robin type: Assigns connections in order

- Most recently used (MRU): Attempts to use existing machines for the workload but can spin up new VMs if needed. 

- Weighted scheduling: Used when the server's hardware capabilities vary, allocating more connections to the more powerful servers. 

# NIC Teaming 
One of the common single points of failure in a server is the NIC. Also, the NIC may be overwhelmed by the amount of traffic flowing in and out of the server. NIC teaming combines two or more NICs into a single virtual NIC with a single IP address configuration. The virtual NIC aggregates the bandwidth of the physical NICs, allowing a lot more traffic through the connection. When one NICs continue functioning, eliminating the NIC as a single point of failure. NIC teaming provides both failover capabilities and link aggregation. 

Red Hat Linux Enterprise 6, 7, and 8 and Windows Server 2016 have NIC teaming capabilities built in. Before these OSs provided the functionality, proprietary software form the NIC vendors provided teaming. 

Note: The switch the NICs are connected to must also be configured for NIC teaming. Not all switches support NIC teaming. Microsoft Windows Server 2016 supports up to 32 NICs in a single team. 

# Manage Disaster Recovery 
Most organizations have a DRPs in place. The plans address the balance between mitigation cost and the cost of lost assets/time/resources. Disaster recovery planning includes alternates sites where business functions can be transferred. DRPs must be tested regularly. 

# Sites 
One aspect of disaster recovery is the management of the physical business sites. If there is a major catastrophe that damages the organization's primary business, a second location may be designated to take over operations. The key to defining this secondary site is based on how quickly the site can return the business to normal operations. 

Hot sites are designed for an immediate takeover of operations in the event of a disaster. They have all the equipment necessary for the business such as servers, workstations, network devices, office furniture, ect. Hot sites are costly and data is replicated to the hot site regularly to ensure that it has up to date content. 

Warm sites contain the necessary space for your data center and business offices and some of the required computer and network hardware. Some equipment needs to be brought in, and some configuration needs to occur. Data has to be migrated to the warm site. Less expensive upfront than a hot site, but it also requires more time to get the business up and running. 

Cloud sites contain the necessary office space, without the essential equipment such as workstations, servers, network devices, and office furniture. Data has to be migrated to the cold site. A cold site is basically just the building, and the rest of the equipment must be brought in before the site can take over operations. Power, HVAC, and physical space are all that are provided. 

Whether your DR site is hot, warm, or cold, it is important to consider the importance of geographically dispersed locations. If the DR site is far enough from the primary site, then large scale natural disasters, or regional conflicts should not affect it. There are legal requirements for different countries, data replication time, and onsite staff. 

Many organizations now look to the cloud as a replacement for traditional hot, warm, or cold sites. CSPs offer DRaaS options. It's relatively easy to replicate a VM configuration from your onsite data center to the cloud. CSPs have their own geographically dispersed locations, redundancy, and disaster recovery capabilities. A cloud based DR solution may meet the needs of many smaller organizations that couldn't normally consider a traditional multi-site solution. 

# Data Replication 
Replication is copying data to another server or another site to retain business continuity, maintain scalability, or keep data near to users. Replication may occur on several scales, from server to server to site to site. 

Example 1: A virtualization server replicates its VMs to a second virtualization server. If the primary virtualization server fails, the second takes over with fully up to date VMs. In this case, both virtualization servers exist at the same site, and the goal is high availability for the VMs. 

Example 2: A virtualization server replicates its VMs to a second virtualization server. If the primary virtualization server fails, the second takes over with fully up to date VMs. In this case, both virtualization servers exist at different sites, and the goal is high availability for the VMs. 

Example 3: Server replicate their stored data to other servers, in either the same site or a remote site. This structure ensures current copies of the data and keeps a copy of the data "near" the users. AD Domain Controller, for example, replicate user and computer account data among each other. 

The primary system replicates data changed data blocks continually. Constant replication is also referred to as "continuous replication". The replication process occurs in the background, permitting users to access the data without interruption. Constant replication is different than regular backups, where files must be closed to be duplicated. 

Periodic replication: Replication of changed data between the primary and the destination device occurs based on a preconfigured schedule, such as every 30 minutes. 

# Asynchronous Versus Synchronous Replication 
These two replication types vary by how they confirm to the client machine or replication control, that the replication process was successful. 

With asynchronous replication, data is sent to the primary storage (a database, for example). Confirmation that the data was written is sent to the client machine. The data is then replicated to the second database server, and it responds to the first database server with a confirmation. A problem arises if the primary server fails. The secondary may not actually have the replicated data, but the client computer believes that it does. The data is then lost. 

With synchronous replication, the client machine is not informed that the transaction was successful until both servers have a copy of the data. 

Application consistent replication (or backup) can see data on the HDD, like other replication methods. However, it can also see application data stored in RAM and pending I/O operations. This backup process is ore comprehensive, resulting in a quicker restore process.  

File locking occurs when multiple copies of a file exist, and one of those copies is opened for editing. When that happens the other copies are locked and unchangeable. The goal is to avoid a situation where a user in one location modifies a file at the same time that a user in another location modifies a copy of that file. In that situation, there will be three copies of the file: the original, unmodified copy, the copy edited by the first user, and the copy modified by the second user. This situation is untenable. File locking mitigates this by denying the second user the ability to modify the file until the first user has committed the changes. 

When working with databases, you must recognize the difference between mirroring and replication. Mirroring is a complete duplicate of the database on a different server (probably at a different site). The mirrored copy acts as an immediate failover data source. The main focus of mirroring is database availability. 

Replication is concerned with data availability. Data and database objects replicate to different databases to ensure the data is near the users who will consume it. This replication provides greater efficiency. 

# BiDi Replication 
Some replication services use a multi-master structure, where two or more servers replicate data between them. Bidirectional replication updates information in either direction. 

Because changes are made at multiple servers, client computers do not have to maintain expensive WAN connections to update or access information. 

In other replication infrastructures a single master server maintains the definitive copy of the data, and it replicates that data to secondary servers. 

Replication takes many forms. It is frequently configured in conjunction with backups to ensure service and data availability. There are many replication technologies, and they vary by application and by application requirements. Replication should be a part of your organization's overall DRP. 

# Data Recovery 
There are distinct phases of disaster recovery planning. Organizations can adjust these phases as needed, but in general, all companies will need to address the following concerns:

1. Audit all IT resources, on premises, cloud, public, and private.

2. Identify mission critical services, data, and vendors.

3. Define responsibilities and assign them to specific roles. 

4. Define achievable recovery goals.

5. Manage remote data storage and remote sites. 

6. Test the components of the DRP. 

The DRP should include realistic RTO and RPO targets, as well as backup and restore goals. A DRP is just that: a plan. It needs to be reviewed and tested periodically to ensure that it works as expected. Testing is the only way to be sure that the plan covers all aspects of the business.

# Disaster Recovery Testing 
One key consideration is how often the DRP should be tested (at least annually). Testing needs to have clear and measurable goals. Next, roles and responsibilities are carefully defined. Finally, a debriefing process is used to apply what was learned from the test. All of these test components should be standardized and documented for clarity and consistency. 

# Testing Types

- Paper test

- Walk through

- Tabletop/Simulated failover

- Parallel recovery using a non-production test environment

- Live failover (cutover)

- Sandbox 