# Usages of this module.
Compute unit needs robot server(IP adress and port) for sending controll commands and RCA server(IP adress and port) for recieving controll commands. These servers must run when compute unit starts.

This module can process several commands:
1. Simple command - would be transfered to robot driver.
2. Exit command - this process would be close with all sub process and correctly shut down from robot driver.
3. Recieve data of compliting robot command and transfere it to RCA.

Also this module(**in develop**):
1. Recieve data from sensors and use it for processing complicated command.
2. Send to sensors last recieved robot position.
3. ~Complicated command - saved in data base if it is not saved already, and would be processed.~
