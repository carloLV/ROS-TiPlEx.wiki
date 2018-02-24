#Description
In this use case I will show all the flow for a correct creation of the planning domain and some info on the Execution part. First we'll take a look on which functions and decives have been used and then we will dig into ROS-TiPlEx and its usage.
# What is in the use case
The use case is based on a **Husky Robot**, by clearpath robotics. All the details for installing its packages are [here](http://wiki.ros.org/Robots/Husky). In the specific you will need the packaged *husky_gazebo*, *husky_navigation* and *husky_viz*. 
In the use case the Husky will be able to move in an unkonwn environment, following position messages and to make pictures in determined point of interests. The shot of pictures is based on a specific message.
The power of ROS-TiPlEc is that changing robot, the process of configuration will be the same, and the user doesn't have to rewrite all the code for the P&S domain, but just use the GUI.
# Running the use case
To run the use case, go in the folder of ROS-TiPlEx and run the command  
**`tbot_testing_env/launch/tbot_testing.launch`**.
This will run Gazebo, RViz and will bring up everything to try the P&S.
After this, you have to start the Mongo DB, and to do it in a new terminal run following commands:  
- **`rosparam set mongodb_port 62345`**  
- **`rosparam set mongodb_host localhost`**  
- **`rosrun mongodb_store mongodb_server.py`**.  
Now you will need another terminal to run the python server that will be used by the node *rosbridge_server*, to exchange messages with the GUI. To run the node, go to the folder with the GUI code and run in new terminal  
**`python -m SimpleHTTPServer 9000`**.  
Once everything is up you can start running the nodes for each layer of the configuration. This part is described in following paragraph.
# Use the interface: Robot Expert
In a new terminal, to start the comunication between ROS on the robot and the ROS-TiPlEx node run:  
**`rosrun robot_knowledge_base back_robot_side.py`**  
Now on your browser (I used Chrome) go to **localhost:9000** and chose your side, in this case *robot_side*. Here starts the configuration, that will be explained using some screenshots.
![clientR0](https://github.com/carloLV/ROS-TiPlEx/blob/master/images/clientR01.png)
![clientR1](https://github.com/carloLV/ROS-TiPlEx/blob/master/images/clientR02.png)
![clientR2](https://github.com/carloLV/ROS-TiPlEx/blob/master/images/clientR03.png)

