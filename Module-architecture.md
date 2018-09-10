# Architecture of compute unit

![](https://wmpics.pics/di-SPF3.png)

This module was decomposed on some sub modules:
1. RCAConnector - class for accepting and parsing commands from RCA, and sending data from sensors and robot.
2. RobotConnector - class for sending controll commands to robot and receiving commands about their execution.
3. DataBase - class for saving complicated commands.
4. Executor - class for processing commands. Has realisation of simple commands, and get decomposition of complicated commands from database.
5. MathModule - class for solving forward and reverse mechnic task for current robot.
6. Sensor adapter - submodule for creating and controlling process of sensors for current robot.