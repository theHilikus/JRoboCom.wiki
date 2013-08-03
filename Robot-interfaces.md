The interfaces are the command centre of the robot. It is how you give instructions to the robot. In other words, the strategies you write in your `run()` method will manipulate and query the command centre. They are grouped in three categories which match the name of the reference in the Bank to access them; instead of duplicating the description here, each will point to the actual Java Interface where the javadoc will explain how to use it and what is the purpose of each command (method) 

## [control](https://github.com/theHilikus/JRoboCom/blob/master/jrobocom-core/src/main/java/com/github/thehilikus/jrobocom/robot/api/RobotAction.java)
_control_ is used to give active commands to the robot, such as move or turn
### Example

    @Override
    public void run() {
        control.move();
        control.turn(true);
    }
## info
## world 