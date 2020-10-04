In order to run the software for this project, access to a lxplus machine is required.

Once you have login details for your account, type: ```ssh -Y <USERNAME>@lxplus.cern.ch```

# Bash setup

Once the connection to the server has been established, a few functions have to be run.

```bash
########################################################################
###                     NEEDED FOR CMP MODEL SIMULATION              ###
########################################################################
export RUCIO_ACCOUNT=$USER
export ATLAS_LOCAL_ROOT_BASE=/cvmfs/atlas.cern.ch/repo/ATLASLocalRootBase
export ALRB_TutorialData=/afs/cern.ch/atlas/project/PAT/tutorial/cern-jan2018/
alias setupATLAS='source ${ATLAS_LOCAL_ROOT_BASE}/user/atlasLocalSetup.sh'

# Run rucio_init to set up rucio
alias rucio_init='lsetup rucio; voms-proxy-init -voms atlas'

# Set up Athena
setupATLAS
```

I recommend putting these lines of code in your [bashrc](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html) (for a simple guide on bashrc, check [this link](https://unix.stackexchange.com/questions/129143/what-is-the-purpose-of-bashrc-and-how-does-it-work)).

A recommended bashrc file can be found in the [sample_files](../tree/master/sample_files) directory



## Choosing a release
https://atlassoftwaredocs.web.cern.ch/athena/athena-releases/