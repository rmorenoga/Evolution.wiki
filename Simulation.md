The modular robot system is simulated using the V-REP simulator, this page describes how the robot is built inside the simulation, how it is controlled and which parameters are received from Java to test the robot. For a description on how the simulated environments are built see Simulated Environment.

#Module

The basic module can be seen in the following figure: 

![](https://cloud.githubusercontent.com/assets/11059521/10183920/f81c6790-66fa-11e5-9654-d010b95273ec.png)

 The basic module is composed of two parts which are built using basic shapes found in the simulator, the north part and the south part, both parts are symmetrical and are joined together by an actuated rotational joint element. 

The module parts do not posses a way to automatically attach to other modules but this connections are simulated using force sensors which act as rigid mechanical joints. Force sensors have the advantage of being capable of registering force and torque information and can "break" if forces or torques go above a prespecified threshold which makes them useful for future tests.

Each module posses a set of 6 proximity sensors, as simulated IR sensors, which point in the 6 directions of the 6 planar faces of the module. 

#Control Script


#Java Messages and Parameters