# Courses

The YCRC Bouchet cluster can be made available for Yale courses with a suitable computational component. The YCRC hosts over a dozen courses on the clusters every semester.

!!! warning
    All course allocations are temporary. All associated accounts and data will be removed one month after the last day of exams for that semester. See [End of Semester Course Deletion](#end-of-semester-course-deletion).

## For Instructors
 If you are interested in using a YCRC cluster in your Yale course, please fill out the course account request form. If at all possible, please let us know at least two weeks prior to start of classes so we can plan accordingly, even if you have used the cluster in a previous semester.

[Submit Course Account Request](https://research.computing.yale.edu/course-request){ .md-button }

## Course ID

Your course will be given a specific `courseid` based on the Yale course catalog number. This `courseid` is used in the course account names and in the web portal URL.

## Course Accounts

All members of a course, including the instructor and TFs, will be given temporary course accounts. These accounts take the form of `courseid_netid`. Course accounts are separate from any research accounts a course member may already have. As with all cluster access, you must be on the [VPN](/clusters-at-yale/access/vpn/) to access the web portal if you are off campus.

All course-related accounts are subject to [the same policies and expectations as standard accounts](/clusters-at-yale/access/accounts/) and [Rules of Behavior](https://docs.ycrc.yale.edu/clusters/bouchet-rob/).

!!! info "New to HPC?"
    Are you new to HPC clusters? Or used one before but new to Yale's systems? We encourage you to watch our [Introduction to HPC workshop](https://www.youtube.com/watch?v=Wvao_o1ACBQ).
    On Bouchet, you can also get a guided, hands-on introduction from our [Open WebUI assistant](../../ai/open-webui.md#new-to-the-cluster).

### Course-specific Web Portal

Your course also has a course-specific web portal, based on [Open OnDemand](/clusters-at-yale/access/ood/), accessible via the URL (replacing `courseid` with the id given to your course):

```
courseid.ycrc.yale.edu
```

Please authenticate using your standard NetID (without the `courseid_` prefix) and password. 

### SSH Access

To access your course account via terminal and [`ssh` authentication](https://docs.ycrc.yale.edu/clusters-at-yale/access/ssh/), connect to the cluster using your course account name. For example:

```
ssh courseid_netid@bouchet.ycrc.yale.edu
```

If you already have a researcher account (one that is just your NetID) on one of the clusters, the course account will already be setup with any ssh keys previously uploaded to your researcher account. To add a new key, [upload your new key](https://sshkeys.ycrc.yale.edu/) and it will be delivered to all of your accounts within a few minutes.


## Course Storage

Each course is typically granted:
 
| Storage   | Quota                  |
|-----------|------------------------|
| Project   | 4 TiB (shared)         |
| Scratch   | 10 TiB (shared)        |
| Home      | 125 GiB per member     |

Each course's project directory includes a shared directory that instructors and TFs can use to share materials with the whole class:

```
/nfs/roberts/project/<courseid>/shared
```

If your course needs more than the default 4 TiB of project storage, please contact us at research.computing@yale.edu. See our [cluster storage documentation](https://docs.ycrc.yale.edu/data/hpc-storage/) for details about the different classifications of storage.


## Partitions for Courses

Compute resources for courses are available in the `education` or `education_gpu` partitions. You can request these nodes for your jobs using the `-p partition_name` flag. See our [Slurm documentation](/clusters-at-yale/job-scheduling/) for more information on submitting jobs. Note you will be sharing these partitions with other courses. If your jobs need to exceed the restrictions of the partitions, please have your instructor or TF contact us.  

Please use the `education` and `education_gpu` partitions whenever you can. If you need resources they can't provide, course members may also use the [public partitions of the cluster](https://docs.ycrc.yale.edu/clusters/bouchet/#public-partitions). However, we request that students [be respectful](/clusters-at-yale/access/accounts/) in their usage as not to disrupt ongoing research work.

### Hardware

--8<-- "snippets/education_partitions.md"

!!! note "6-hour limit for Open OnDemand sessions"
    Open OnDemand sessions in the `education` and `education_gpu` partitions are limited to 6 hours. If you need longer sessions, please have your instructor or TF contact us.

### Interactive Jobs

```
salloc -p education 
```

or if you need to request a GPU

```
salloc -p education_gpu --gpus=1
```

### Batch Jobs

Add the following to your submission script:

```
#SBATCH -p education
```

or if you need to request a GPU

```
#SBATCH -p education_gpu --gpus=1
```

### Web Portal

In any of the app submission forms, select the correct partition name into the "Partition" field.


## AI Tools & Coding Agents
 
!!! warning "Do not run coding agents on login nodes"
    Login nodes are shared by everyone on the cluster and are meant only for light tasks like editing files and submitting jobs. Please run coding agents and other AI tools inside a compute job instead.

For guidance on using AI tools on the cluster, see our [AI documentation](https://docs.ycrc.yale.edu/ai/).

## Cluster Maintenance

Bouchet undergoes regularly scheduled maintenance four times a year. The maintenance schedule is published [here](https://research.computing.yale.edu/system-status).

Please account for the cluster unavailability when developing course schedules and (for students) completing your assignments.

## End of Semester Course Deletion

As mentioned above, all course allocations are temporary. All associated accounts and data will be removed one month after the last day of exams for that semester. If you would like to retain any data in your course account, please download it prior to the deletion date or, if applicable, submit a request to research.computing@yale.edu to transfer the data into your research account. 

A reminder of the removal will be sent to the instructor to see if it needs to be delayed for any incompletes (for example). **Students will not receive a reminder.** Instructors, if you would like to retain course materials for future semesters, please submit a request to research.computing@yale.edu to have the materials stored in our course repository. 

## Frequently Asked Questions

!!! tip "Getting help"
    When contacting us, note that we respond during business hours, **Monday–Friday, 9 a.m.–5 p.m.** For questions about assignments, course content, or your code, please contact your instructor or TF first.

### Partitions & Sessions
 
??? question "Which partition should I use for my course work?"
    Use `education` for CPU workloads and `education_gpu` for GPU workloads whenever possible. These partitions are intended for course use and generally have resources readily available to students. Course members may also use public partitions when needed.
 
??? question "Why is my Jupyter or RStudio session taking a while to start in the education partition?" 
    This is usually not caused by a lack of resources. When the education nodes are idle, other users' scavenge jobs may run on them. When you request a session, those jobs must be preempted before yours can start, so a wait of up to about 5 minutes is normal when the partition is busy. **Submitting multiple sessions will not help your session start sooner and may increase wait times for everyone in the course.** Please also delete sessions you're no longer using.

??? question "My Jupyter kernel keeps restarting or shutting down"
    Your session most likely ran out of memory (RAM). Increase **Memory per CPU core in GiB** before launching your session.
 
### Errors & Connection Issues
 
??? question "I'm getting `Error – failed to map user (NetID)`"
    Make sure you are using your course-specific URL (e.g., `courseid.ycrc.yale.edu`). If the error persists, you probably haven't been added to the course account yet. Ask your instructor or TF to contact us so we can add you.
 
??? question "My session is running, but the RStudio interface won't load"
    Try the [RStudio troubleshooting steps](https://docs.ycrc.yale.edu/clusters-at-yale/access/ood-rstudio/#troubleshoot-rstudio-server-app-does-not-respond). If that doesn't help, please [contact us](/#get-help).
 
??? question "My session is running, but the JupyterLab interface won't load"
    Please [contact us](/#get-help).
 
??? question "I'm getting `This website is under heavy load (queue full)` or `Proxy error`"
    Please [contact us](/#get-help).
 
### Accounts & Coursework
 
??? question "Can I use my course account for research or personal projects?"
    No. Course accounts are temporary and intended for coursework only. They are removed after the semester, and students will not receive a reminder beforehand.
