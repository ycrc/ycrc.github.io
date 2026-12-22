# Data Storage

Below we highlight some data storage options at Yale that are appropriate for research data. For a more complete list of data storage options, see the [Storage Finder](https://storage-finder.yale.edu/).
If you have questions about selecting an appropriate home for your data, [contact us](/#get-help) for assistance.

## HPC Cluster Storage

- **Capacity: Varies. Cost: Varies**
- **Sensitive data is only allowed on the [Milgram](/clusters/milgram/) and [Hopper](/clusters/hopper/) clusters**
- **Only available on YCRC HPC clusters**

Along with access to the compute clusters we provide each research group with cluster storage space for research data. The storage is separated into three quotas: Home, Project, and 60-day Scratch.
Each of these quotas limit both the amount in bytes and number of files you can store. Details can be found on our [Cluster Storage](/data/hpc-storage/) page.

Additional project-style storage allocations can be purchased. See [here](/data/hpc-storage/#request-additional-storage) for more information.

## Ark Nearline Storage

- **Capacity: Currently 10-250TiB per allication. Cost: $2/TiB/Month**
- **No sensitive data is allowed**
- **Accessed via shared drive and Globus**
- **Data is replicated offsite for safety**

PIs may request an allocation on Ark. 
You will be asked for a quota, the netids of the users who should have access, and a charge account (COA). 
The allocation will be structured similar to a cluster's project space: a folder for each netid, and a shared folder. 
Ark allocations are accessed via the Ark Globus endpoint (Yale CRC Ark) and not mounted on YCRC's clusters.
For more information, see the [Ark documentation](/data/ark).

## Google Drive via EliApps

!!! warning
    ** Changes to Google Drive pricing **
    
    ITS has informed us of a number of changes to the EliApps Google Drive quotas, including shared drives.

    - **As of 8/15/23, all new EliApps accounts will have a free quota of 5GB.**
    - **As of 7/1/24, all existing EliApps accounts will have a free quota of 5GB.**
    - **Quotas beyond 5GB will be available for $145/TB/yr**

    Therefore, you should probably not consider Google Drive on EliApps for storing large amounts of data.  ITS suggested alternatives
    are Storage@Yale, Teams/SharePoint, or DropBox.

- **Capacity: 400,000 file count quota, 5TiB max file size. Cost: Free**
- **No sensitive data (e.g. ePHI, HIPAA)**
- **Can be mounted on [your local machine](https://www.google.com/drive/download/) and transferred to via [Globus Google Drive Connector](/data/globus)**

Google Drive is a cloud service for file storage, document editing and sharing. All members of the Yale community with an EliApps (Google Workspace for Education) account have storage at no cost in the associated Google Drive account. Moreover, EliApps users can request Shared Drives, which are shared spaces where all files are group-owned. For more information on Google Drive through EliApps, see our [Google Drive documentation](/data/google-drive).

## Storage @ Yale

- **Capacity: As requested. Cost: See below**
- **No sensitive data (e.g. ePHI, HIPAA) for cluster mounts**
- **Can be mounted on the cluster or computers on campus (but not both)**

Storage @ Yale (S@Y) is a central storage service provided by ITS. S@Y shares are accessible on campus computers and data stored on them can be transferred to and from the clusters using the Globus app (see below)

| Type        | Use                                                                            |
|-------------|--------------------------------------------------------------------------------|
|Object Tier  |Good for staging data between cloud and clusters                                |
|Active Tier  |Daily use, still copy to cluster before using in jobs                           |
|Archive Tier |Long term storage, low access. [Make sure to properly archive](/data/archive/)  |
|Backup Tier  |Low-access remote object backup. [Make sure to properly archive](/data/archive/)|

For pricing information, see the [ITS Data Rates](https://yale.service-now.com/it?id=rates_charges&service_group=e0502b7a1b3d3704f61dfeeccd4bcbab&service_offering=f4688dcd6fbb31007ee2abcf9f3ee400). All prices are charged monthly for storage used at that time.

To request a share, press the “Request this Service” button in the right sidebar on the [Storage@Yale website](https://yale.service-now.com/it?id=service_offering&sys_id=f4688dcd6fbb31007ee2abcf9f3ee400). 

**Globus access** : To access S@Y on the clusters, use [Globus](/data/globus) with the 'Yale CRC McCleary' mount point (Path: '/SAY') and [stage the data](/data/staging) to [Project](/data/hpc-storage/#project) or [Scratch](/data/hpc-storage/#scratch) before running jobs.

If you elect to use archive tier storage, be cognizant of [its performance characteristics](/data/archive).

!!! warning "Transfer node access to S@Y discontinued"
    Please note, we will no **longer be supporting use of transfer nodes** for accessing S@Y data on Bouchet and newer clusters; legacy support for this on McCleary will be discontinued sometime in 2026. 

## Microsoft Teams/SharePoint

- **Capacity: 25 TB, 250 GB per file. Cost: Free**

You can request a Team and 25TiB of underlying SharePoint storage space from [ITS Email And Collaboration Services](https://yale.service-now.com/it?id=support_article&sys_id=bbd672721b6a141029b375d4cc4bcbf4). For more information on the relationship between Teams, SharePoint, and OneDrive, see the official [Microsoft post on the subject](https://support.microsoft.com/en-us/office/collaborating-with-teams-sharepoint-and-onedrive-9ea6aa07-6e5e-4917-9267-d4d361da3dea).

## Dropbox at Yale

ITS offers departmental subscriptions to DropBox for a low cost (currently $23.66/user/year).

- **Unlimited storage** (take this with a grain of salt)
- **Low risk data only**

[For more information about DropBox at Yale, see the ITS website.](https://yale.service-now.com/it?id=service_offering&sys_id=29c43a8e1b51c1500a3986ecdc4bcb4c)

## Box at Yale

!!! warning "Box Phase Out 2026-03-01"
    ITS will be phasing out Box in March, 2026. They recommend migrating to Microsoft 365.
    For more information visit the ITS [Box At Yale](https://yale.service-now.com/it?id=service_offering&sys_id=ff584dcd6fbb31007ee2abcf9f3ee4ee).

- **Capacity: 50GiB per user. Cost: Free. 15 GiB max file size.**
- **Sensitive data (e.g. ePHI, HIPAA) only in Secure Box**
- **Can be mounted on your local machine and transferred with [`rclone`](https://rclone.org/)**

All members of the Yale community have access to a share at Box at Yale. Box is another cloud-based file sharing and storage service. You can upload and access your data using the web portal and sync data with your local machines via Box Sync.

To access, navigate to [yale.box.com](http://yale.box.com) and login with your yale.edu account.

For sync with your local machine, install [Box Sync](https://sites.box.com/sync4/) and authenticate with your yale.edu account.

[For more information about Box at Yale, see the ITS website.](https://yale.service-now.com/it?id=service_offering&sys_id=ff584dcd6fbb31007ee2abcf9f3ee4ee)

**To learn more about these options, [see the Yale Collaboration Counts page available through Yale ITS](https://yaleedu.sharepoint.com/sites/collaborationcounts) for details.**
