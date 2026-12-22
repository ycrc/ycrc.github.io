# Ark Nearline Storage

## Overview

Ark is a nearline storage service provided by the YCRC for the safe storage of research data.
The Ark service can accommodate storage allocation up to 250 TiB and is intended for data that is not currently in active use, but will be needed again in the future.
Ark is **not** designed for direct computation on YCRC's clusters — instead, data must be staged from Ark to a YCRC cluster using Globus.

### Data Redundancy

The YCRC maintains two copies — one at MGHPCC and one at West Campus — which protects against major system failure. 
In addition, Ark maintains a week of snapshots, which protects against inadvertent deletion.

!!! tip
     You do not to need to be a YCRC cluster user to use Ark. Ark allocations are accessible via [Globus](/data/globus/) and also accessible as a network mount on your own computer (via SMB). 

## Request Ark Storage

Allocations can only be requested by full-time Yale faculty or staff members who are [eligible to serve as a Principal Investigator (PI) for external grants](https://your.yale.edu/policies-procedures/1310-principal-investigator-eligibility-requirements-sponsored-projects#1310.1).
Other members of the group can be given access to the allocation by request. 
No [high risk data](https://cybersecurity.yale.edu/data-classification) may be stored on Ark. HIPAA and NIST 800-171 data are prohibited on Ark. 

Ark costs $2/TiB/month, billed monthly, and covers two copies of your data. 
Storage charges are based on requested allocation, not actual usage.

To request an Ark allocation, please fill out the [Ark Storage Request form](https://ppms.us/yale/req/?pf=49&project=true&form=220). 
You will be asked for the following information.

- Valid COA for charging
- NetIDs of all group members who should have access
- The requested quota (quotas are currently limited to 10-250 TiB, in increments of 5 TiB)

## Use Ark Storage

### Organiziation

Ark allocations are organized similar to the project storage space on the YCRC clusters. 
A subdirectory will automatically be created for each allocation user.
That directory is readable by all users of that allocation, but writable only by the specific user. 
In addition, a `shared` subdirectory is created that is readable and writable by all allocation users.

The set of users that have access to an allocation is determined by the allocation owner (PI) and, for YCRC cluster users, is not the same as that PI's cluster group.

### Access Your Allocation and Data

Ark is available in two ways. Ark is **not** designed for direct computation on YCRC's clusters — instead, data must be staged from Ark to a YCRC cluster using Globus.

#### Globus

- Connect to the Ark Globus endpoint "Yale CRC Ark", and navigate to `<allocation-name>`. We will confirm your `<allocation-name>` with you after approval of your Ark storage request.
- From there you can stage data to Bouchet cluster storage (e.g. scratch) or transfer to any other Globus endpoint.

#### Mount Ark on Your Own Computer

- **Windows**: Mount `\\ark.ycrc.yale.edu\<allocation-name>` using `yale\netid` as the username and your NetID password.
- **Mac**: In Finder, use "Go → Connect to Server" and enter `smb://ark.ycrc.yale.edu/<allocation-name>` as a "registered user." Authenticate with your NetID and password.

#### Access via Linux

- **Linux**: Use `smbclient` on the command line:
  ```
  smbclient //ark.ycrc.yale.edu/<allocation-name> -U <netID> -W Yale
  ```

### Add Additional Users

If you would like to add additional users to an existing allocation, the PI of the allocation can submit a request to [research.computing@yale.edu](mailto:research.computing@yale.edu) and include the PI's name and the netids of any users to be added to the allocation. 
All changes to allocation membership require PI approval.
Each new user will be granted a subdirectory as described above.

## Maintenance and Downtime

While the YCRC will make an effort to minimize downtime, we cannot guarantee 100% availability.
In particular, MGHPCC has an annual full outage that typically lasts at least one day, during which Ark will not be available.
In addition, the YCRC may perform routine maintenance that could disrupt access.
The YCRC will provide communication in advance of planned downtimes so that you can plan accordingly.
