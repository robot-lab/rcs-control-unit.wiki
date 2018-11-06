# Architecture of compute unit
![](https://wmpics.pics/di-SPF3.png)

This module was decomposed on some sub modules:
1. [RCAConnector](https://github.com/robot-lab/rcs-control-unit/wiki/Class-overview/#rcaconnector-source) - class for accepting and parsing commands from RCA, and sending data from sensors and robot.
2. [RobotConnector](https://github.com/robot-lab/rcs-control-unit/wiki/Class-overview/#robotconnector-source) - class for sending controll commands to robot and receiving commands about their execution.
3. [DataBase](https://github.com/robot-lab/rcs-control-unit/wiki/Class-overview/#database-source) - class for saving complicated commands.
4. [Executor](https://github.com/robot-lab/rcs-control-unit/wiki/Class-overview/#executor-source) - class for processing commands. Has realisation of simple commands, and get decomposition of complicated commands from database.
5. [MathModule](https://github.com/robot-lab/rcs-control-unit/wiki/Class-overview/#mathmodule-source) - class for solving forward and reverse mechnic task for current robot.
6. [Sensor adapter](https://github.com/robot-lab/rcs-control-unit/wiki/Class-overview/#sensoradapter-source) - submodule for creating and controlling process of sensors for current robot.

---
## RCAConnector [[source](https://github.com/robot-lab/rcs-control-unit/tree/master/src/RCAConnector)]
Class for connecting to RCA server and processing comunication with it. 

For use needs to set port and ip adress of RCA server in contructor:   
`RCAConnector rcaConnector("localhost", 9099);`

When gets new data emit signal `void signalNextCommand(QString, QVector<double>);`.

For sending data use slot `void slotWriteToServer(QVector<double>);`

---
## RobotConnector [[source](https://github.com/robot-lab/rcs-control-unit/tree/master/src/RobotConnector)]
Class for connecting to robot's server and processing comunication with it. 

For use needs to set port and ip adress of RCA server in contructor:   
`RobotConnector robotConnector("localhost", 59002);`

When gets new data emit signal `void signalNextCommand(QString, QVector<double>);`.

For sending data use slot `void slotWriteToServer(QVector<double>);`

[Here](https://docs.google.com/document/d/1X8ovHE3-GQ8ukjAwEPfAjeU3v3Jixgf-3XP_BiTwzL4/edit) is description of communiction protocol with manipulators.

[Here](https://github.com/OlegMoiseev/Telezshka/wiki/Communication-protocol) is description of communiction protocol with cart.

---
## DataBase [[source](https://github.com/robot-lab/rcs-control-unit/tree/master/)]
**Class not included in current version.**

----
## Executor [[source](https://github.com/robot-lab/rcs-control-unit/tree/master/src/Executor)]

Class for processing commands.

For using needs to get instances of RobotConnector and RCAConnetor:  
`Executor executor(rcaConnector,robotConnector);`

Command aply with metod: `slotToApplyCommand(const QString &id, QVector<double> params)`. Where `id` is name of command, and `params` - parametrs for this command.

Now supported next commands: 

*In development command description changed to enum ExectorCommand, it may be returned to string description in future*

| command name | enum member |  parametrs description |
|:---:|:---:|:---|
| m | SEND_TO_ROBOT | command to move robot - postion in generalised cordinate system |
| a | SEND_TO_RCA | command to send to RCA(data recieved from robot) |
| e | SHUT_DOWN | command for shutting down system |
| s | RECV_FROM_SENSOR | command for accepting new data from sensor |
| f | SEND_TO_SENSOR | command to send current robot position to sensor |

---
## MathModule [[source](https://github.com/robot-lab/rcs-control-unit/tree/master/src/MathClass/)]

Provides four functions for transforming command params:
1. `QVector<double> sendToRCATransformation(QVector<double> params)` - use in processing "SEND_TO_RCA" command
2. `QVector<double> sendToRobotTransformation(QVector<double> params)` - use in processing "SEND_TO_ROBOT" command
3. `QVector<double> sendToSensorTransformation(QVector<double> params)` - use in processing "SEND_TO_SENSOR" command
4. `QVector<std::array<double, 7>> MathModule::sendAfterSensorTransformation(const std::array<double, 6> jointCorners, std::vector<std::array<double, 7>> objects)` - use in transformating answer from sensors.

This function get current params for command and returns changed params, which would be used later. 

---
## SensorAdapter [[source](https://github.com/robot-lab/rcs-control-unit/tree/master/src/SensorAdapter)]
 
### SensorAdapter

Class for work with sensors. Has vector of `SensorConller` and manages signals between Executor and sensor controllers.

For usage constructor needs vector with tuples of parametrs for sensor controllers. For example: 

`sensorAdapter({ {"SensorAdapter/tmp/echo.exe",6, -1, "SensorAdapter"} })`

### SensorController

Class for managing sensor's process(launching, terminating, comunicating).

For usage in constructor should set sensor's program name, size of read block and id of sensor. Also may be set working directory and size of write block.

This class logs program activities(launching, crashing) and errors from stderr, reads data from stdout and write data to stdin.