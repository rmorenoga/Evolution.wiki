The modular robot system is simulated using the V-REP simulator, this page describes how the robot is built inside the simulation, how it is controlled and which parameters are received from Java to test the robot. For a description on how the simulated environments are built see Simulated Environment.

![](https://cloud.githubusercontent.com/assets/11059521/10195777/f287b7da-6754-11e5-968e-f31a01896ac7.png)

#Module

The basic module can be seen in the following figure: 

![](https://cloud.githubusercontent.com/assets/11059521/10183920/f81c6790-66fa-11e5-9654-d010b95273ec.png)

 The basic module is composed of two parts which are built using basic shapes found in the simulator, the north part (modNorth) and the south part (modSouth), both parts are symmetrical and are joined together by an actuated rotational joint element. The modNorth part acts as the base part of the module, this can be seen in the model hierarchy in the left panel of the simulator.

The module parts do not posses a way to automatically attach to other modules but connections are simulated using force sensors which act as rigid mechanical joints. Force sensors have the advantage of being capable of registering force and torque information and can "break" if forces or torques go above a prespecified threshold which makes them useful for future tests. Following the original module prototype force sensors are only placed in two opposite faces as indicated by the picture and only chains of modules can be formed.

Each module possesses a set of 6 proximity sensors, as simulated IR sensors, which point in the 6 directions of the 6 planar faces of the module. 

The module building process was based on the first tutorial of the V-REP [manual] (http://www.coppeliarobotics.com/helpFiles/en/bubbleRobTutorial.htm) and more in information about how to build robots in V-REP can be found there.

#Control Script

Each robot model or element can have its own script on V-REP, in the case of the basic module the control script is attached to the modnorth part as in the following picture:

![](https://cloud.githubusercontent.com/assets/11059521/10195647/4c9e68f0-6754-11e5-898e-cb92749fd04b.png)

By double clicking the script icon a new window is opened in which the script controlling the module can be modified. The control scripts are witten in the LUA language and inside this script all the parts of the robot that are attached to the base part can be read and controlled, this includes the actuated rotational joint and the proximity sensors. More information about using control scripts inside V-REP can be found [here](http://www.coppeliarobotics.com/helpFiles/en/scripts.htm).

The modules are controlled using a CPG (Central Pattern Generator) controller based on the oscillator controller in [Crespi et al](http://infoscience.epfl.ch/record/130734). The oscillator equations are solved using an Euler solver using the following functions:

    function updateCPG(number)
        if (teta3) then
            teta1new = teta1 + dteta0() * dt;
            ampli1new = ampli1 + dampli1 * dt;
            dampli1new = dampli1 + ddampli1(dampli1,ampli1,amp) * dt;
	    offset1new = offset1 + doffset1 * dt;
            doffset1new = doffset1 + ddoffset1(doffset1,offset1,offset) * dt;	
		
	    teta1 = teta1new;
	    ampli1 = ampli1new;
	    dampli1 = dampli1new;
            offset1 = offset1new;
	    doffset1 = doffset1new;
        end
    end
	    
		function ddampli1(dampli1, ampli1, amp)
			ar = 50
			return ar*((ar/4)*(amp-ampli1)-dampli1)
		end
		
		function ddoffset1(doffset1, offset1, offset)
			ax = 30
			return ax*((ax/4)*(offset-offset1)-doffset1)
		end
	
		function dteta0()
			v = 0.65
			wij = 7;
			if (suffix==-1) then
				return (2*math.pi*v)+(wij*math.sin(teta3-teta1+(phasediff1))) -- +phase
			elseif (nextsuffix>=robotCount) then
					return (2*math.pi*v)+(wij*math.sin(teta2-teta1-(phasediff0)))-- -phase
				else 
					return (2*math.pi*v)+(wij*math.sin(teta2-teta1-(phasediff0)))+(wij*math.sin(teta3-teta1+phasediff1))
			end
			
		end

In here the oscillator parameters are `teta1`, the oscillator phase, `ampli1`, the oscillator amplitude, and `offset1`, the oscillator offset point. The parameters `teta2` and `teta3` contain the phase information received from the next and last neighbors. 
 
When replicated each module has a suffix number attached to its name, this number can be read by using the following function:

    suffix= simGetNameSuffix(nil)

where `nil` indicates the function to obtain the suffix of the module that the robot is attached to. The communication between modules is achieved by using the suffix number and each module will only send or receive information from the following and preceding numbered modules:

    simSendData(nexthandle,2,'next',teta1)
    simSendData(lasthandle,3,'last',teta1)
    teta2 = simReceiveData(2,'next')
    teta3 = simReceiveData(3,'last')

Each time step the script calculates a step of the oscillator during the [actuation part](http://www.coppeliarobotics.com/helpFiles/en/childScripts.htm) of the simulation, the phase parameter `teta1` is sent to the next and last neighbors and their phase information is received, finally the output of the oscillator is used to set the rotational actuator target position:

    angle = (math.pi/2)*(offset1+(math.cos(teta1)*ampli1))
    simSetJointTargetPosition(centralMotor,angle)



#Java Messages and Parameters