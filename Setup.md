In order to run the software for this project, access to a lxplus machine is required.

The code will be organised and run in a bash terminal. See [here](https://linuxconfig.org/bash-scripting-tutorial-for-beginners) for a useful bash tutorial.

Once you have login details for your account, type: ```ssh -Y <USERNAME>@lxplus.cern.ch```

# Bash setup

Once the connection to the server has been established, a few things have to be set.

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

A recommended bashrc file can be found in the [sample_files](../tree/master/sample_files) directory.


# User defined functions

In bash, user can define and use self-made functions. I have listed the ones I used the most during this project in the functions.sh file in the [sample_files](../tree/master/sample_files) directoy.

I recommend having this file saved as ```.functions.sh``` in your home directoy (you can reach such directory by typing ```cd ~```). The period at the beginning of filename indicated that the file is hidden to the user. To see a list of files in a directory including the hidden files, type ```ls -a```.

I will refer to the functions in this file as they are needed.

# Choosing a release

The whole project consisted of _generation_, _simulation_, _reconstruction_, and _analysis_ of events. The software used for these 4 steps is not the same, and the Athena environment for each is optimised in separate releases of the framework. These are constantly updated, and new versions are continuously released. Choosing the right release of the Athena framework to use for a specific task is not trivial, and there is little user-friendly guidance on how to do so.

Asking people who know more is not a stupid idea, and it's common to look at other peoples code and see what release they used for the task of interest.

The releases used in this project for each step are called with functions in the ```.functions.sh``` script.


https://atlassoftwaredocs.web.cern.ch/athena/athena-releases/

