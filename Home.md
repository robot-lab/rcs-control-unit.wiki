Welcome to the rcs-control-unit wiki!

Compute unit is a module in robot control system for transfering command to robot driver and recieving information from sensors related to this robot. Also it can process commands which depends from data recieved from this sensors.

You can read [class overwiev](https://github.com/robot-lab/rcs-control-unit/wiki/Class-overview) to learn about CU structure.

Also you can learn about [supported sensors](https://github.com/robot-lab/rcs-control-unit/wiki/sensors).

You can read about useages of this module [here](https://github.com/robot-lab/rcs-control-unit/wiki/User-stories)

![](https://pp.userapi.com/c850216/v850216677/5589f/rwOMLcKWN8w.jpg)
---
***In develop***  
**For using**

You can configurate this module using cinfig. Config description is below:

'#' - is comment to the end of line.

Parametrs for RCA connector: IPadress port  
`localhost 9099`  
Parametrs for robot connector: IPadress port  
`localhost 59002`  
number of sensors  
`1`  
path to sensor program  
`SensorAdapter/echoSensor/echoSensor.exe`  
path to folder for sensor program  
`SensorAdapter`  
intput block and output block  
`6 -1`  
...