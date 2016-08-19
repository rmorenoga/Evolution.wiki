# Compiling V-REP without a GUI

Starting from [version 3.3.0](http://www.coppeliarobotics.com/helpFiles/en/versionInfo.htm) the V-REP source code can be compiled without any QT dependency for use with no Graphical User Interface (GUI). This helps when running on clusters and workstations that only come with text based terminals. This page contains a very short guide on how to compile V-REP without QT on Ubuntu, just the basic steps are showed, if there is any problem with the compilation process you can refer to the V-REP [forum](http://www.forum.coppeliarobotics.com/) or this [post](http://www.forum.coppeliarobotics.com/viewtopic.php?f=9&t=5409&p=23250&hilit=without+qt#p23250). 

# Preparing to compile 

**Notice:** This guide assumes that you are using an Ubuntu 14.04 or newer system.

First, all the no QT dependencies that are listed in the [normal compiling guide](http://www.coppeliarobotics.com/helpFiles/en/compilingVrep.htm) must be downloaded and installed: 

```shell
$ sudo apt-get install lua5.1 lua5.1-doc lua5.1-lgi lua5.1-lgi-dev lua5.1-policy lua5.1-policy-dev
$ sudo apt-get install liblua5.1-0 liblua5.1-0-dbg liblua5.1-0-dev liblua5.1-dev
$ sudo apt-get install libboost-all-dev
```

Both the [V-REP simulator](http://www.coppeliarobotics.com/downloads.html) and its source code must be downloaded, taking notice of them being the exact same version (i.e. for simulator version 3.3.0 the 3.3.0 version of the source code should be downloaded).

The source code and the simulator come packed as compressed archives so they must be extracted to a convenient location.

Last but not least, make sure the gcc or another similar compiler is installed in Ubuntu.







