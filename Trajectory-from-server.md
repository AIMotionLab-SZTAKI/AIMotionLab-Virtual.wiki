# Purpose

To make the simulated vehicles behave as close to the real vehicles as possible, some functionalities have been created that allow a simulation to connect to a server to collect the trajectories of the vehicles. The trajectories of real vehicles are planned by a trajectory planner script that sends the information to a server which sends it on to the vehicles. The TrajectoryDistributor class connects to the server and on a separate thread, it receives trajectory data whenever available and distributes them among the vehicles that take part in the simulation. For this to work, the simulated vehicles are expected to have a RemoteTrajectory type of trajectory object.

## TrajectoryDistributor class

The class can work in two different modes:
* ```skyc_play_mode = False```: the default mode where the server sends all the trajectory information (bezier curves) and commands (take off, start, land, etc.). At the end of the scenario, the server also sends the entire thing as a SKYC file that the class saves to hard disk.
* ```skyc_play_mode = True```: where the class loads the trajectories from a SKYC file, initializes the vehicles and waits for a "show" command from the server.

The constructor of the class needs the list of simulated vehicles, a file path of where to save or from where to load the SKYC file, and a boolean to determine which mode the class is supposed to run in. Then, the instance of the class can be connected to the server with the *connect()* method by specifying the IP address and the port of the server. After that, the background thread can be started. It runs simultaneously with the simulator so as not to cause jams during simulation.

## RemoteTrajectory class

