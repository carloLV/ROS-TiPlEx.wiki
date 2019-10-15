#Description
In this use case I will show all the flow for a correct creation of the planning domain and some info on the Execution part. First we'll take a look on which functions and decives have been used and then we will dig into ROS-TiPlEx and its usage.
# What is in the use case
The use case is based on a **Husky Robot**, by clearpath robotics. All the details for installing its packages are [here](http://wiki.ros.org/Robots/Husky). In the specific you will need the packaged *husky_gazebo*, *husky_navigation* and *husky_viz*. 
In the use case the Husky will be able to move in an unkonwn environment, following position messages and to make pictures in determined point of interests. The shot of pictures is based on a specific message.
The power of ROS-TiPlEc is that changing robot, the process of configuration will be the same, and the user doesn't have to rewrite all the code for the P&S domain, but just use the GUI.
# Running the use case
Refer to the information in [ROS-TiPlEx docker](https://github.com/carloLV/ros-tiplex-docker) to run the demo scenario.     
~~To run the use case, go in the folder of ROS-TiPlEx and run the command**`tbot_testing_env/launch/tbot_testing.launch`**.This will run Gazebo, RViz and will bring up everything to try the P&S.After this, you have to start the Mongo DB, and to do it in a new terminal run following commands:- **`rosparam set mongodb_port 62345`**- **`rosparam set mongodb_host localhost`** **`rosrun mongodb_store mongodb_server.py`**.Now you will need another terminal to run the python server that will be used by the node *rosbridge_server*, to exchange messages with the GUI. To run the node, go to the folder with the GUI code and run in new terminal  
**`python -m SimpleHTTPServer 9000`**.Once everything is up you can start running the nodes for each layer of the configuration. This part is described in following paragraph.~~
# Use the interface: Robot Expert
In a new terminal, to start the comunication between ROS on the robot and the ROS-TiPlEx node run:  
**`rosrun robot_knowledge_base back_robot_side.py`**  
Now on your browser (I used Chrome) go to **localhost:9000** and chose your side, in this case *robot_side*. Here starts the configuration, that will be explained using some screenshots.
## Define your SV
![Robot Scenario](https://github.com/carloLV/ROS-TiPlEx/blob/master/images/robotExpert.gif)
As a robot expert and a knower of the domain of application, I expected that you know the capabilities of your robot and know precisely what kind of actions it will perform.
So here in the first box it is possible to insert the **unique** string that will be used as ID of one your State Variable. In the next section all the inserted State Var will be displayed and clicking on them is possible to edit each one (see next section). The button permits to have a summary of what info has been inserted in ROS-Tiplex.
## Edit your SV
In the add link section is possible insert all the edges between the states of the State Var. For planning purpose, each edge has a ROS topic assigned, and it is part of the job of the robot expert to fill this space. In practice, to change state an action should occur, and actions in ROS are defined using topics (and messages). To insert a link just put the two states in the boxes and press **Add link**.  
Once you have inserted all links, click **Show graph** and your SV associated graph will be displayed. Now, clicking in each node, you can add info to them using the input box on the right of the screen. Once the node has been edited, it will turn in green. When all node are green you can confirm data with the button provided.
## Resume and confirm
Here all your SV will be displayed, with their info. You can read that and in the next section it is possible to add *synchronization rules*. These rules will define the constraints between 2 SV and it is supposed that the robot expert knows which kind of constraints occur. Once all it is defined we will send data to the MongoDB with the button **Send 2 DB**. 
# Use the interface: Robot Expert
![Planner Scenario](https://github.com/carloLV/ROS-TiPlEx/blob/master/images/planningExpert.gif)

