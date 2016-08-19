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

Last, but not least, make sure gcc or another similar compiler is installed in Ubuntu.

# Compiling 

Make sure to run V-REP at least once by going to the extracted simulator folder and executing the _vrep.sh_ file from a terminal window, but keep it closed for the compiling process.

Inside the extracted source code folder will be a folder named _v\_rep_, copy or move this folder inside the extracted simulator folder (where _vrep.sh_ is located).

Inside the _v\_rep_ folder search for a file named _makefile\_noGui\_noGl_ and rename this file to _makefile_.

The current _makefile_ that was just created is missing one line, just open it and insert the following line next to the lines similar to it:

```shell
gcc $(CFLAGS) -c sourceCode/mainContainers/applicationContainers/interfaceStackContainer.cpp -o interfaceStackContainer.o
```

Save the modified _makefile_.

Using a terminal window go to the source code _v\_rep_ folder location (inside the simulator folder) and execute the _make_ command with no arguments.

If the process ends with no errors a new folder inside _v\_rep_ named _lib_ should appear, inside _lib_ the shared library _libv\_rep.so_ should be present.

# Running the compiled V-REP

To run the compiled V-REP just copy the newly created _libv\_rep.so_ file to the simulator folder (where _vrep.sh_ is located) and replace the file of the same name. Run V-REP by executing _vrep.sh_ from a terminal window, this time no GUI should be opened but you will still be able to see V-REP running in the terminal.

