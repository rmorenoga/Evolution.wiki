The evolutionary algorithm runs on the Java side, the JEAF evolutionary algorithm framework is used as a basis to set up the process. JEAF provides a library of classes that can be used to configure and run different types of evolutionary algorithms. Three parts have to be defined in order for JEAF to work: An objective function class, a main class and a configuration file.

#Objective Function

The objective function determines how the fitness is measured. A general objective function receives the information needed to evaluate an individual or a solution in the evolutionary algorithm, evaluates it and returns the corresponding fitness. 

An objective function class example can be checked [here](../../blob/master/VREPControl/src/evolutionJEAFParallelRemote/CalcFitnessMazeRS234.java) and will be described below. 

## Packing parameters
The method in charge of performing the evaluation on the objective function class is `evaluate`, this method receives and individual from the evolutionary algorithm as a real number (Double) array.  

    public double evaluate(double[] values) {

this `values` are then packed as a string [signal](http://www.coppeliarobotics.com/helpFiles/en/meansOfCommunication.htm) by using the java [remoteApi](http://www.coppeliarobotics.com/helpFiles/en/remoteApiOverview.htm) functions provided by V-REP:  

                // Pack Floats into one String data signal
		FloatWA ControlParam = new FloatWA(3);
		float[] CP = new float[3];
		CP[0] = ampli;
		CP[1] = offset;
		CP[2] = phase;
		ControlParam.setArray(CP);
		CharWA strCP = new CharWA(1);
		strCP.setArray(ControlParam.getCharArrayFromArray());

In the case of the example the individual parameters represent the CPG controller parameters to be used in all modules when doing the fitness test. 

Other parameters necessary for the simulation are also packed into string signals to be sent to the simulator, this includes the number of modules to be used in simulation, their orientation and the maximum time for the simulation to take:

                // Pack Integers into one String data signal
		IntWA NumberandOri = new IntWA(Numberofmodules + 3);
		int[] NO = new int[Numberofmodules + 3];
		NO[0] = Numberofmodules;
		NO[1] = MaxTime;
		NO[2] = myRank;
		for (int i = 3; i < Numberofmodules + 3; i++) {
			NO[i] = orientation[i - 3];
		}
		NumberandOri.setArray(NO);
		CharWA strNO = new CharWA(1);
		strNO.setArray(NumberandOri.getCharArrayFromArray());

The environment setting is also sent as a String:

                // Maze Parameters (Already a string)
		char[] mazeseq = new char[] { 's' }; // Default Maze Sequence
		// char[] mazeseq = new char[]{'s','l','s','s','l','s','l','s','l','l'};
		CharWA strSeq = new CharWA(1);
		strSeq.setArray(mazeseq);

## Communicating with V-REP

A vrep object is created in order to communicate with the simulator, communication starts when `vrep.simxStart()` is invoked and the previously packed signals are set in the simulation.

    // Simulator interaction start
			remoteApi vrep = new remoteApi(); // Create simulator control object
			vrep.simxFinish(-1); // just in case, close all opened connections
			// Connect with the corresponding simulator remote server
			int clientID = vrep.simxStart("127.0.0.1", 19997, true,
					true, 5000, 5);

			if (clientID != -1) {
				// Set Simulator signal values
				vrep.simxSetStringSignal(clientID, "NumberandOri", strNO,
						vrep.simx_opmode_oneshot_wait);
				vrep.simxSetStringSignal(clientID, "ControlParam", strCP,
						vrep.simx_opmode_oneshot_wait);
				vrep.simxSetStringSignal(clientID, "Maze", strSeq,
						vrep.simx_opmode_oneshot_wait);

##Running the simulation

The method `RunSimulation` is used then to run the now configured simulation test

    rfitness = RunSimulation(vrep, clientID, MaxTime, myRank);

The `RunSimulation` method starts the simulation and monitors whether the termination signal `finished` is set:

    // Start Simulation
		int ret = vrep.simxStartSimulation(clientID,
				vrep.simx_opmode_oneshot_wait);
		System.out.println("Start: " + ret + " sim: " + threadnum);
		// Setting up and waiting for finished flag
		vrep.simxGetIntegerSignal(clientID, "finished", out,
				vrep.simx_opmode_streaming);
		out.setValue(0);

The `finished` signal information may contain garbage or never be set, so an appropriate maximum time for the simulator to terminate is defined and checked every time the signals is read:

    while (out.getValue() == 0) {
			if (vrep.simxGetIntegerSignal(clientID, "finished", out,
					vrep.simx_opmode_buffer) == vrep.simx_return_ok) {
				// We received a fitness signal and everything is ok
				// System.out.println("Retrieved Signal: "+Integer.toString(out.getValue()));
			} else {
				// We have not received the fitness message and out may contain
				// garbage so we set it up to 0 again
				out.setValue(0);
				stopTime = System.currentTimeMillis();
				elapsedTime = stopTime - startTime;

				if (elapsedTime > 300000) {
					System.out
							.println("Too much time has passed attempting to restart simulator");
					fitnessout[0] = -1; // This signals that the output is not
										// ok and the simulator should be
										// restarted
					fitnessout[1] = 1000;
					return fitnessout;
				}
			}
		}


Once `finished` is set the simulation is stopped and the results are read, it is important to stop listening to the `finished` signal since it could cause memory problems if left unattended:

                // Stop listening to the finished signal
		vrep.simxGetIntegerSignal(clientID, "finished", out,
				vrep.simx_opmode_discontinue);

		// Stop simulation
		vrep.simxStopSimulation(clientID, vrep.simx_opmode_oneshot_wait);

		// Read simulation results
		ret = vrep.simxGetStringSignal(clientID, "Position", datastring,
				vrep.simx_opmode_oneshot_wait);
		if (ret != vrep.simx_return_ok) {
			System.out.println("Position Signal not received");
		}

		out2.initArrayFromCharArray(datastring.getArray());

The results signal `Position` data could also be corrupted or may never arrive, if this happens the `RunSimulation` method returns an error by placing a `-1` value in the first position of its return array. If everything is alright the method returns the fitness reported by the simulator in the second position of its return array:

    if (out2.getArray().length == 0) {
			// If out2 is empty the simulator is not working properly and should
			// be restarted
			System.out.println("out2 is empty");
			fitnessout[0] = -1; // This signals that the output is not ok and
								// the simulator should be restarted
			fitnessout[1] = 1000;
			return fitnessout;
		}

		fitnessout[0] = 0;
		if (out2.getArray()[0] == 0) {
			// The robot could get out of the maze so the fitness is the time it
			// spent
			fitnessout[1] = out2.getArray()[1] * 0.01f;
		} else if (out2.getArray()[1] == 0) {
			// The robot could not get out of the maze so the fitness is the
			// distance to goal + the maximum time allowed
			fitnessout[1] = out2.getArray()[0] + (float) MaxTime * 0.01f;
		}

		// Return the fitness of the run
		return fitnessout;


After the simulation is run communication with the simulator server is terminated:

    vrep.simxFinish(clientID);

The total fitness is then calculated depending on the the type of test, for this example the robot is run in three different sub-environments and the fitness is calculated depending on how many sub-environments the robot is able to solve, finally the `evaluate` method returns the total fitness:

double fitnessd;

		if (fitness[0] <= (float) MaxTime * 0.01f) {
			if (fitness[1] <= (float) MaxTime * 0.01f) {
				if (fitness[2] <= (float) MaxTime * 0.01f) {
					fitnessd = ((fitness[0] + fitness[1] + fitness[2]) / 3) - 4f;
				} else {
					fitnessd = fitness[2] - 4f;
				}
			} else {
				fitnessd = fitness[1] - 2f;
			}
		} else {
			fitnessd = fitness[0];
		}

                return fitnessd;


## If something fails...

If the objective function class fails to communicate with the simulator it will retry a set number of times:

    // Number of retries in case of simulator crash
		int maxTries = 5;

		// Retry if there is a simulator crash
		for (int j = 0; j < maxTries; j++) {

			// Simulator interaction start
			remoteApi vrep = new remoteApi(); // Create simulator control object
			vrep.simxFinish(-1); // just in case, close all opened connections
			// Connect with the corresponding simulator remote server
			int clientID = vrep.simxStart("127.0.0.1", 19997 - myRank, true,
					true, 5000, 5);

			if (clientID != -1) {// Simulator interaction start
                        .
                        .
                        .
                        } else {
				// No connection could be established
				System.out.println("Failed connecting to remote API server");
				System.out.println("Trying again for the " + j + " time");
				continue;
			}

			break;
		}

Also if the results data is not sent correctly or not sent at all the program will attempt to restart the simulator itself by using the `RestartSim()` method:

    if (rfitness[0] == -1) {
						RestartSim(myRank, j);
						continue;
					}

This method uses the `ProcessBuilder` class to terminate the simulator using the `killall` linux command and restarts it in headless mode with the `MazeBuilder` scene opened. Check the [JEAF Main Class](JEAF Main Class) to see a similar process.




#JEAF Main Class

#JEAF Configuration File
