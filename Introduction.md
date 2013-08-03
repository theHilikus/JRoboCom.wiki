# What is JRoboCom?
JRoboCom is a programming game where the goal is to conquer the robot world by destroying all enemy robots while multiplying your own population. Each player writes beforehand the Java program that their team of robots is going to be executing once the battle begins. The fight between robots is done by transferring your code to other enemy robots so as to disable them, control them to do actions beneficial to you (infect their friends, for example) or just make them destroy themselves.

The interesting aspect of the game is that once the battle starts, the player has no control of its robots. In other words, the code uploaded to the robot has to predict and anticipate all the desired strategies and possible scenarios the robots might encounter

# How does it work?
The game provides a simple interface to control the actions that each robot executes; but because the code is written by you, the strategy to win can be totally unique. Some of the key actions that a robot can use in its strategy are creating another robot, transferring its banks to its neighbour (friend or foe), moving forward, scanning the fields in front to detect another robot, getting remote information about its neighbour's state or, ultimately, dying. Each action has a complexity associated with it which will determine how many cycles the robot needs to execute the command.

Note that there is no action to kill another robot since robots can only control other robots by uploading banks to them. The simplest way to kill an enemy in JRobocom is to have a bank with a `die` command that a robot will transfer to its enemy and the enemy will then execute.

For more details, check the [[Concepts]] page

### Ready to start?
Follow the [[Environment Preparation]] to configure the game dependencies