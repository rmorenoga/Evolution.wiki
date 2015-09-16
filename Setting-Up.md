#Setting Up

To set up the evolutionary system the simulation in V-REP and the Java Evolutionary framework (JEAF) should be downloaded and set up. This guide will concentrate on setting up the evolution on an Ubuntu 14.04 64 bit computer. This project uses java so a jre or jdk version 1.7 or newer should be installed on the pc. The whole project is set up as an Eclipse (https://eclipse.org/) project.

##MPJ

In order for the JEAF framework to work the mpj library should be installed, to do this first download it from the mpj-express project page http://mpj-express.org/download.php the mpj library comes in a compressed folder and can be put anywhere on the file system, we recommend to uncompress it in a folder under the /home/ folder (for example /home/username/MPJ/). The following lines should be added to the .bashrc file (for version 0.43 of mpj):

    export MPJ_HOME=/home/username/MPJ/mpj-v0_43
    export PATH=$MPJ_HOME/bin:$PATH

and they should go before the line that says:

If not running interactively, don't do anything

After restarting the user session in Ubuntu MPJ should be ready to work.