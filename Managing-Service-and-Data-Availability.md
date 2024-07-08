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