In this chapter, I will give you more insight on the ROS-TiPlEx overview, as you will better understand the idea behind the implementation. To know more about the specific task of each layer go to the section **How ROS-TiPlEx works**
# Layered
![LayerArch1](https://github.com/carloLV/ROS-TiPlEx/blob/master/images/layerArch1.png)
ROS-TiPlEx is designed in a **layered architecture**. This approach gives us the chance to create different abstraction layers, each of them linked to a specific aspect of the software and to a precise type of user. furthermore, using this layered approach gives the possibility to rewrite some layers to adapt the software to other features, without modifying the entire code. The most interesting layer, in this case, is the *Layer 3*, because it is possible to replace it with a new one that acts as an interface for another software of Planning and Scheduling, instead of **PLATINUm**.
>>>>>>> cc5df155f56f554f59a2eafcac8fa3c36abeb9c2
Here follows a brief description of the layers implemented. 
## Layer 0
This is the lowest level and acts as an interface between a robot running ROS and ROS-TiPLEx. The most important thing of this layer is that is able to extract from the robot only the information needed to the P&S domain. So here it is the first layer of abstraction, from the robot to my software.
## Layer 1
Here it is the first layer for the configuration. The user of this layer is an expert in robotics, that knows everything about the robot, about its topics and nodes and about what task it will be able to do. Using his knowledge, the expert can use the interface to create the first layer of knowledge for ROS-TiPlEx. Note that the expert of robotics has no knowledge about the planning domain, but he will just configure some task of the robot, guided by the GUI.
## Layer 2
Here starts the administration of the P&S domain. This layer is referred to a P&S expert that knows how to create the best domain and knows its rules. So he takes info from the previous layer and acts on them, in order to produce a suitable output for the 3rd layer that will perform the final step. Again I want to stress the fact that this expert doesn't know anything about the robot, but he will just use some info and the GUI to produce a good output for the P&S software.
## Layer 3
This layer is completely automated and hence doesn't need any configuration. All the data to build the Planning domain (a *.ddl* file) and the Scheduling domain (building some Java class discussed later), are read from the database, both the one inserted from Layer 1 and Layer 2.
## PLATINUm
This is the P&S software and to connect this to the robot, we need to do some adjustment. In fact, the connection between PLATINUm and the robot is performed thanks to the rosbridge_server, used by **Java code**. The big amount of variables in this context make the totally automatic creation of the Java code not possible (yet), so the expert of PLATINUm has to use some auto-generated code to build a suitable class for the Scheduling domain. This class will send all messages to ROS and will be used 
![LayerArch2](https://github.com/carloLV/ROS-TiPlEx/blob/master/images/layerArch2.png)
