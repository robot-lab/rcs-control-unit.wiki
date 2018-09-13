# Architecture of compute unit
Compute unit is a module in robot control system for transfering command to robot driver and recieving information from sensors related to this robot. Also it can process commands which depends from data recieved from this sensors.

![](https://wmpics.pics/di-SPF3.png)

This module was decomposed on some sub modules:
1. [RCAConnector](https://github.com/robot-lab/rcs-control-unit/wiki/Class-overview/#rcaconnector-source) - class for accepting and parsing commands from RCA, and sending data from sensors and robot.
2. [RobotConnector](https://github.com/robot-lab/rcs-control-unit/wiki/Class-overview/#robotconnector-source) - class for sending controll commands to robot and receiving commands about their execution.
3. [DataBase](https://github.com/robot-lab/rcs-control-unit/wiki/Class-overview/#database-source) - class for saving complicated commands.
4. [Executor](https://github.com/robot-lab/rcs-control-unit/wiki/Class-overview/#executor-source) - class for processing commands. Has realisation of simple commands, and get decomposition of complicated commands from database.
5. [MathModule](https://github.com/robot-lab/rcs-control-unit/wiki/Class-overview/#mathmodule-source) - class for solving forward and reverse mechnic task for current robot.
6. [Sensor adapter](https://github.com/robot-lab/rcs-control-unit/wiki/Class-overview/#sensoradapter-source) - submodule for creating and controlling process of sensors for current robot.
7. [MultithreadingWorker](https://github.com/robot-lab/rcs-control-unit/wiki/Class-overview/#multithreadingworker-source) - submodule for execute lyambda in anouther qtthread.

---
## RCAConnector [[source](https://github.com/robot-lab/rcs-control-unit/tree/master/RCAConnector)]
Class not included in current version.

---
## RobotConnector [[source](https://github.com/robot-lab/rcs-control-unit/tree/master/RobotConnector)]
Class not included in current version.

---
## DataBase [[source](https://github.com/robot-lab/rcs-control-unit/tree/master/)]
Class not included in current version.

----
## Executor [[source](https://github.com/robot-lab/rcs-control-unit/tree/master/Executor)]

Class for processing commands.

Command aply with metod: `slotToApplyCommand(const QString &id, QVector<double> params)`. Where `id` is name of command, and `params` - parametrs for this command.

Now supported next commands:  

| command name | parametrs description |
|:---:|:---|
| m | command to move robot - postion in generalised cordinate system |
| a | command to send to RCA(data recieved from robot) |
| e | command for shutting down system |

---
## MathModule [[source](https://github.com/robot-lab/rcs-control-unit/tree/master/)]
Class not included in current version.

---
## SensorAdapter [[source](https://github.com/robot-lab/rcs-control-unit/tree/master/SensorAdapter)]
Class not included in current version.

---
## MultithreadingWorker [[source](https://github.com/robot-lab/rcs-control-unit/tree/master/MultiThreadingWorker)]
Simple class with one slot `slotToDoSomething(const std::function<void()>& func)` which execute lyambda in his QtThread.