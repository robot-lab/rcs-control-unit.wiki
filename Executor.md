## [Executor](https://github.com/robot-lab/rcs-control-unit/tree/master/Executor)

Class for processing commands.

Command aply with metod: `slotToApplyCommand(const QString &id, QVector<double> params)`. Where `id` is name of command, and `params` - parametrs for this command.

Now supported next commands:  

| command name | parametrs description |
|:---:|:---|
| m | command to move robot - postion in generalised cordinate system |
| a | command to send to RCA(data recieved from robot) |
| e | command for shutting down system |