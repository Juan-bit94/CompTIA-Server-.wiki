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