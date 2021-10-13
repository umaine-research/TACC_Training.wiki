QIIME2 Microbiome Analysis Software
===============
![](https://i.imgur.com/Gm9nnUy.png)

---

If you are using the HPC for metabarcoding analysis of eDNA samples, TACC has a preinstalled version of QIIME2 for processing amplicon data. The current version supported by TACC is Qiime2-2021.4. It is recommended to read through the documentation on how to use the software ([https://docs.qiime2.org/2021.4/](https://docs.qiime2.org/2021.4/)). You can install and run on a conda native environment or using a virtual machine. TACC currently uses a container called singularity to run the software, if you choose to use the virtual machine install. It is recommended to read the documentation in detail for installation ([https://docs.qiime2.org/2021.4/install/](https://docs.qiime2.org/2021.4/install/)). 

Once you have installed the current version of QIIME2, the [Moving pictures tutorial](https://docs.qiime2.org/2021.4/tutorials/moving-pictures/) is a great introduction and will get you started with how to run the software using example data, before beginning with your own data. 

Submitting jobs at TACC is done using a slurm script, which sends your job (‘run’) to a queue and schedules it to run once an open node is available. You can find out more about the Slurm Workload Manager [here](https://slurm.schedmd.com/documentation.html).

<br />
