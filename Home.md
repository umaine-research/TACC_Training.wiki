![TACC](https://www.tdl.org/wp-content/uploads/2010/02/TACC_logo.png)
Account Setup
============

If you are interested in obtaining more information about using the services at TACC for your research needs, please contact UMaine’s [ARCSIM](https://umaine.edu/arcsim/) group at  [um.arcsim@maine.edu](mailto:um.arcsim@maine.edu).

**_If you have been contacted by your research advisor, or project coordinator about joining an existing project on TACC, please use the information provided below to get started._**

In order to use TACC systems, you must register for an account and have a cellphone or other accepted device nearby to set up Multi-Factor Authentication (MFA). 

1. Please go to [https://portal.tacc.utexas.edu/account-request](https://portal.tacc.utexas.edu/account-request) and create a new account (DO NOT check the box for PI-eligible). Then watch for the account confirmation email and click on the link in that email to confirm your identity.

2. Once you have done that, go back to the portal and login again to set up MFA. (It might take 24 hours for our system to accept the new account. If it doesn’t work the first time, don’t panic!)

3. Email Kevin Wentworth at [kevin.wentworth@umaine.edu](mailto:kevin.wentworth@umaine.edu) with your account information and he will attach your account to the correct project allocation.

If you need assistance with HPC account setup, storage allocations, or login access please fill out the Advanced Research Computing [services request form](https://umaine.edu/arcsim/arc-services-request/).

Once your user account is attached to your project, you should be able to follow the user guide (see below) for the system you are on. 

<br />

>Any questions regarding getting things working can be directed to TACC via the "Consulting">”Submit a Ticket” link on the user portal detailed in the help section below.

Help Desk
============

If you need to access support from TACC, you will need to open a consulting ticket. There is a link on the portal homepage (highlighted below), or you can click on the link [here](https://portal.tacc.utexas.edu/tacc-consulting/-/consult/tickets/create). 

![reference link](https://i.imgur.com/63xZyUV.png)


User Guides
============

Please read through the user guide associated with the specific cluster you are using to run your jobs. The primary resource used by UMaine-eDNA is the Stampede2 supercomputer. 

[Stampede2 User Guide](https://portal.tacc.utexas.edu/user-guides/stampede2)

[Maverick2 User Guide](https://portal.tacc.utexas.edu/user-guides/maverick2)

[Longhorn User Guide](https://portal.tacc.utexas.edu/user-guides/longhorn)

<br />

Connecting to TACC
============

The ‘ssh’ command is the standard way to connect to Stampede2. SSH is available within Linux and from the terminal app in the MAC OS. If you are using Windows, you will need an SSH client, such as [PuTTY](http://www.putty.org/), [Bitvise](http://www.bitvise.com/), [OpenSSH](http://www.openssh.com/). Initiate a login session as follows to connect to any available node on Stampede2:  

```ssh username@stampede2.tacc.utexas.edu```

To connect with X11 support (usually required for applications with graphical user interfaces):  
```ssh -X username@stampede2.tacc.utexas.edu```

To connect to a specific login node:  
```ssh username@login2.stampede2.tacc.utexas.edu```

You will then be prompted to enter your TACC password, followed by a six digit MFA security code randomly generated using the MFA pairing method you used for account setup on the TACC User Portal. To change your MFA method or for additional information, read through the documentation on [Multi-factor Authentication at TACC](https://portal.tacc.utexas.edu/tutorials/multifactor-authentication).

<br />

Directories
============

There are currently three main directories on the Stampede2 cluster that you will need to know: 

![directories](https://i.imgur.com/9phrwjb.png)


1. **Home directory:** This directory has a quota of 10GB of storage and 200,000 files. This directory is backed up regularly, and not purged. Additionally, home directories are shared across nodes and have a path as follows:

	```/home/12345/username```

    Home directories can also be called by their environmental variable:

	```$HOME```
    
2. **Work Directory:** This directory has a quota of 1TB of storage. Currently there are two versions of the work directory, ```$WORK``` and ```$WORK2```. The ```$WORK``` directory is no longer in use and is now mounted as work_old to enable files to be transitioned to the updated directory ```$WORK2```. 

3. **Scratch Directory**: This directory has no storage quota. This directory is a temporary storage space. Files that have not been accessed in ten days are subject to purge. Deliberately modifying file access time (using any method, tool, or program) for the purpose of circumventing purge policies are prohibited.

<br />


Software
============

TACC has a generous number of pre-installed software modules available for use. You can find a list of available software modules and versions [here](https://portal.tacc.utexas.edu/resources/software-search). I also suggest reading through the [TACC Software User Guides](https://portal.tacc.utexas.edu/software) for documentation on job scripts and instructions for building and/or running each of the software packages listed in the TACC environment.

<br />


Running Jobs at TACC
============

TACC recommends that you run your jobs out of your resource's ```$SCRATCH``` file system instead of the global ```$WORK2``` file system. To run your jobs out of ```$SCRATCH```, copy (stage) the entire executable/package along with all needed job input files and/or needed libraries to your resource's ```$SCRATCH``` directory.

Compute nodes should not reference the ```$WORK``` file system unless it's to stage data in or out, and only before or after jobs. Your job script should also direct the job's output to the local scratch directory.

<br />

Below are some of the commonly used job management commands:

<table>
  <tr>
    <td><code>squeue -u username</code></td>
    <td>Check job ID, status, runtime</td>
  </tr>
  <tr>
    <td><code>scancel 012345</code></td>
    <td>Cancel job using ID</td>
  </tr>
  <tr>
    <td><code>scontrol show job=000000</code></td>
    <td>Detailed info about job configuration</td>
  </tr>
  <tr>
    <td><code>sbatch --dependency=afterok:012345 myjobscript</code></td>
    <td>Launch a job that is dependent on the completion of another job</td>
  </tr>
</table>

<br />

Slurm Workload Manager
--------------------
Use Slurm’s ```sbatch``` command to submit a batch job to one of the Stampede2 queues as follows:  ```sbatch myjobscript```

Here "myjobscript" is the name of the text file containing the ```sbatch``` directives and shell commands that describe the settings of the job you are submitting. Below is an example of a SLURM sbatch command block that is located at the beginning of your text file:

![slurm_script](https://i.imgur.com/qPQKYBV.png)

<br />

Best Practices for Using TACC
===============

Dozens, (sometimes hundreds) of users may be logged on at one time accessing the file systems. Think of the login nodes as a prep area, where users may edit and manage files, compile code, perform file management, issue transfers, submit new and track existing batch jobs etc. The login nodes provide an interface to the "back-end" compute nodes.

* Do not run jobs on the login node (this includes running software such as R, Python, MATLAB, etc.)

    * If you need interactive access, use the ```idev``` command or Slurm’s ```srun``` to schedule compute nodes

![](https://i.imgur.com/fqcRixX.png)


* Do not run jobs in your ```$HOME``` directory. The ```$HOME``` file system is for routine file management, not routine jobs.

* Monitor your file system's quotas and usage using the ```taccinfo``` command. This output displays whenever you log on to a TACC resource. If you are close to file quota on either the ```$WORK``` or ```$HOME``` file system, your job may fail due to being unable to write output. It's important to monitor your disk and file usage on all TACC resources where you have an allocation.

* **Request Only the Resources You Need.** Make sure your job scripts request only the resources that are needed for that job. Don't ask for more time or more nodes than you really need. The scheduler will have an easier time finding a slot for a job requesting 2 nodes for 2 hours, than for a job requesting 4 nodes for 24 hours. 

* **Test your submission scripts.** Start small: make sure everything works on 2 nodes before you try 20. Work out submission bugs and kinks with 5 minute jobs that won't wait long in the queue and involve short, simple substitutes for your real workload.

* The maximum execution time for one job is **48hrs**. After this time, the job will automatically be cancelled.

* Make sure you allot enough time for your job to run before submitting to the queue. It is not possible to add resources to a job (e.g., allow more time) once you have submitted your job to the queue.

<br />

