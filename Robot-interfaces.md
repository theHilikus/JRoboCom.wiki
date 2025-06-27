The interfaces are the command centre of the robot. It is how you give instructions to the robot. In other words, the strategies you write in your `run()` method will manipulate and query the command centre. They are grouped in three categories which match the name of the reference in the Bank to use them; instead of duplicating the description here, each will point to the actual Java Interface where the javadoc will explain how to use it and what is the purpose of each command (method) 

## [control](https://github.com/theHilikus/JRoboCom/blob/master/jrobocom-core/src/main/java/com/github/thehilikus/jrobocom/robot/api/RobotAction.java)
_control_ is used to give active commands to the robot, such as move or turn
### Example

    @Override
    public void run() {
        control.move();
        control.turn(true);
    }
## info ([remote](https://github.com/theHilikus/JRoboCom/blob/master/jrobocom-core/src/main/java/com/github/thehilikus/jrobocom/robot/api/RobotStatus.java) & [local](https://github.com/theHilikus/JRoboCom/blob/master/jrobocom-core/src/main/java/com/github/thehilikus/jrobocom/robot/api/RobotStatusLocal.java))
_info_ allows the player to find information about the running robot and its neighbour. It also contains the command to disable and enable the neighbouring robot 
### Example

    @Override
    public void run() {
        if (info.isRemoteEnabled()) {
            info.setRemoteActiveState(0); //disable neighbour
        }
    }
## [world](https://github.com/theHilikus/JRoboCom/blob/master/jrobocom-core/src/main/java/com/github/thehilikus/jrobocom/WorldInfo.java)
Provides information about the board and the state of the game

### Example
    
    @Override
    public void run() {
        if (world.getWorldAge() > 50) {
            control.move();
        } else {
            ScanResult result = control.scan();
        }
    }
