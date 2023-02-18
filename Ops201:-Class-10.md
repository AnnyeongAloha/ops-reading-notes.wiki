# [Read : Class 10: Imaging, Backup and Recovery](https://www.veeam.com/)


This topic is important and ties in with today's lab because we will be doing using backups and restoring a win10 VM. 
I also feel like this subject matter is important because when working in the industry, if a a server goes down you'd want to create a backup that server to when it was working. I think that's what patches are for? 

## 12 Powerful Features by Backup Free Edition: 
VeeamZIP Backup
Veeam Explorer for Exchange
Veeam Explorer for Storage Snapshots
Veeam Explorer for SharePoint
Quick Migration for VMware
File Copy Job
VM Copy Job
FastSCP Editor
Native tape support
File level recovery from backup
Whole VM recovery from backup
VM file recovery from backup (VMX, VHD, VMDK, etc.)


# VeeamZIP: Creates an ad-hoc backup of a running VM, gives benefits; 

#### Able to copy a backup to another host without having to power off original VM. 

## Powerful and Flexible Restores:
Supports number of recovery scnenarios; including an entire VM, guest OS files, and individual application items. 

## Quick Migration:
Migrates a live VM between hosts or datastores with minimal downtime and without requiring clusters, shared storage, or even "VMware vMotion" or "Storage vMotion". 


### VeeamZIP specifies two things: What VM you want/need to backup and where the resulting backup file will go to. 

The backup is then deduplicated (within the single VM being backed up) and compressed; significantly lowers backup storage requirements. 
