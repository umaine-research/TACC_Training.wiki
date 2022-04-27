# Overview
This document shows you how to natively install Miniconda3 in your TACC user account, and setup a QIIME2 Conda environment.

## 1. Download the Miniconda installer
`wget http://repo.continuum.io/miniconda/Miniconda3-py39_4.10.3-Linux-x86_64.sh`

## 2. Checksum hash verification
`sha256sum Miniconda3-py39_4.10.3-Linux-x86_64.sh`

> The SHA256 hash for this installer should match the following:
1ea2f885b4dbc3098662845560bc64271eb17085387a70c2ba3f29fff6f8d52f
 - If it does not match, re-download the installer from step 1 and verify the correct hash in step 2.

## 3. Miniconda will now be installed in the default home directory
`bash Miniconda3-py39_4.10.3-Linux-x86_64.sh`

 - Continue through the terms documentation by pressing `ENTER`
 - When prompted to accept the license terms, enter `yes`

> Prompt: Miniconda3 will now be installed into this location:
_**/home1/#####/username/miniconda3**_

 - Press ENTER to confirm the location

A prompt will pop up asking if you would like the installer to initialize Miniconda3 by running conda init, enter `yes`


### _**After installing Conda, open terminal in a new window**_
<br>

## 4. Verify Installation
To see if Conda installed correctly, run the command:
`which conda`

> ~/miniconda3/bin/conda

If installed correctly, the conda path will be returned

## 5. Update Miniconda
Run the following command to update the Conda installer with any dependency changes:
`conda update conda`
- If prompted to update, enter `yes`

## 6. Install wget
Get the wget package to retrieve content for QIIME2 installers
`conda install wget`

<br>
<br>

# Install QIIME2 within the Conda environment

### a. Get the Qiime2 installer

`wget https://data.qiime2.org/distro/core/qiime2-2021.4-py38-linux-conda.yml`

### b. Create a QIIME2 Conda environment

`conda env create -n qiime2-2021.4 --file qiime2-2021.4-py38-linux-conda.yml`

 - This step will take some time for all the dependency packages to be downloaded and extracted

> ### OPTIONAL CLEANUP
`rm qiime2-2021.4-py38-linux-conda.yml`
 - This optional step will remove the installer file to declutter your directory

### c. Activate the Conda environment and required modules in an interactive node
In order to run your QIIME2 Conda environment while in the interactive node (`idev`), run the following commands:

`module load gcc/7.3.0` <br>
`module load gcc/9.1.0` <br>
`module load python3/3.8.2` <br>
`conda activate qiime2-2021.4` <br>

> If running Qiime through a Slurm submission and not an interactive node, include all above commands in your shell script

### d. Test Qiime2 activation
`qiime --help`

### OPTIONAL: Add software/plugins to environment
>NOTE: Environment must be activated before installing additional software 

- MultiQC v.1.12: `conda install -c bioconda -c conda-forge multiqc`

- Qiime2 RESCRIPt: 
`conda install -c conda-forge -c bioconda -c qiime2 -c defaults xmltodict`
<br> `pip install git+https://github.com/bokulich-lab/RESCRIPt.git`


### e. Deactivate environment
 - To deactivate an active Conda environment, and return to the base environment, or activate a different Conda environmnent, run the following command: <br>
`conda deactivate`



