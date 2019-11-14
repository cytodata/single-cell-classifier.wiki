In order to run the project correctly some programs need to be installed.

# clone project
Make sure the project is cloned to you machine. From this point on we will assume you cloned the project to [git-path]/single-cell-classifier

# WSL (Windows users only)
Windows users will need to first setup WSL with linux before continuing with this instruction.

# Install mini anaconda
Anaconda is an python package distributor. It will also install python itself. To install it open bash and run the commands below.

```bash
# download latest mini anaconda
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh

# run installation
bash Miniconda3-latest-Linux-x86_64.sh
source ~/.bashrc

# remove installation file
rm Miniconda3-latest-Linux-x86_64.sh
```

# Setting up conda environment 
To initialize the compute environment used in this project, run:

```bash
cd [git-path]/single-cell-classifier
# Using conda version > 4.7.12
# Step 1: Create the environment
conda env create --force --file environment.yml

# Step 2: Activate the environment
conda activate cytodata-single-cell
```