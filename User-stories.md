# Usages of this module.
This module can process several commands:
1. Simple command - would be transfered to robot driver.
2. Exit command - this process would be close with all sub process and correctly shut down from robot driver.
3. Complicated command - saved in data base if it is not saved already, and would be processed.

Also this module(**in develop**):
1. Recieve data of compliting robot command and transfere it to RCA.
2. Recieve data from sensors and use it for processing complicated command.
