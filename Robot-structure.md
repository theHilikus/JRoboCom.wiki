The code that runs in the robot needs two parts to work: 1 or more banks and a configuration file

## Banks
Banks are Plain Old Java Objects that contain a `run()` method that is to be executed when the bank becomes active. The body of the `run()` method is the player's center of command. This is where strategies are executed and commands are given to the robot's CPU.

A bank is the smallest addressable unit by the player, that means you cannot reference or transfer instructions inside a bank, only complete banks. Only one bank can run at a time, but other banks will be loaded in memory to allow to change operation mode by changing the running bank or to be able to attack enemy robots by transferring banks that contain malicious code.

A bank has a single requirement:
**Inherit from `com.github.thehilikus.jrobocom.player.Bank`**  
The player bank classes need to extend _com.github.thehilikus.jrobocom.player.Bank_. This will identify it as a Bank and not another helper class in the robot. `Bank` contains the method `run()` as an abstract method so as mentioned before, `run()` needs to be implemented with the commands the robot will execute.

### Example
For a sample Bank check [this Java class](https://github.com/theHilikus/JRoboCom/blob/master/jrobocom-samples/simple/bank-jumper/src/main/java/com/github/thehilikus/jrobocom_samples/bank_jumper/JumpBank.java)

## Configuration file
The configuration file is a Java property file named `player.properties` that should be in the root of your robot's jar or in the root of your _bin_ folder (or _target/classes_) if running unpackaged. If using maven, putting it under `src/main/resources/` is the simplest.  
The file contains three properties; one mandatory and two optional
### Mandatory Property
#### Banks
A comma-separated list of fully qualified names of the Banks available in the alpha robot. Since all the descendent robots can receive banks only from their parent or peers, that means the alpha robot needs to have all the banks to be used across the game accessible in memory
Note the order they are given in this list is significant; it is the order they will be in the robot's memory (0-based)
##### Example
This is the _Banks_ property for a robot with 3 banks where the 3 banks happen to be the same

    Banks = com.github.thehilikus.jrobocom_samples.bank_jumper.JumpBank, com.github.thehilikus.jrobocom_samples.bank_jumper.JumpBank, com.github.thehilikus.jrobocom_samples.bank_jumper.JumpBank 

### Optional Properties
#### Author
The creator of the robot, you
#### Team
The name of the team of robots. Be creative

### Example
This is what a configuration file would look like if my Bank was called _JumpBank_ and it was repeated 3 times in the robot

    Author = Alejandro Endo
    Team = Bank Jumper
    Banks = com.github.thehilikus.jrobocom_samples.bank_jumper.JumpBank, com.github.thehilikus.jrobocom_samples.bank_jumper.JumpBank, com.github.thehilikus.jrobocom_samples.bank_jumper.JumpBank 


***

To see what actions are available as part of the game check the [[Robot Interfaces]]