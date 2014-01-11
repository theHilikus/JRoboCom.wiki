Since JRobocom is a programming game, you will need first of all a way to compile Java code, your robot's program. The most common way is to use an IDE such as [eclipse](http://www.eclipse.org/), [netbeans](https://netbeans.org/), etc. How to setup a suitable environment is out of the scope of this guide so I will assume that it's been done, but there are many [guides available](http://www3.ntu.edu.sg/home/ehchua/programming/howto/NetBeans_HowTo.html) online that explain how to do it.

## 1. Create a new Java project for your robot
The robot's code structure is explained in detail in the [[Robot Structure]] page.  

As a quick intro, the robot needs at least one class and one `player.property` configuration file. 
The configuration file should be in the root of your jar. If using maven, this can be accomplished by putting it in `src/main/resources`. The rest of the classes should go in `src/main/java/<some>/<java><package>`, as in any other java project

## 2. Add the game jars as dependencies of your robot project
 The particular instructions depend on your IDE, but in general, there are two ways:

### 2.1 Using maven (easiest)
If you are using maven to manage your dependencies, just add these two dependencies to your project

    <dependency>
        <groupId>com.github.thehilikus.jrobocom</groupId>
        <artifactId>jrobocom-simple-gui</artifactId>
        <version>RELEASE</version>
    </dependency>
    <dependency>
        <groupId>com.github.thehilikus.jrobocom</groupId>
        <artifactId>jrobocom-core</artifactId>
        <version>RELEASE</version>
    </dependency>
This will download the latest version of the game
### 2.2 By hand
Download these two jars  
[GUI](http://search.maven.org/remotecontent?filepath=com/github/thehilikus/jrobocom/jrobocom-simple-gui/1.0.0-beta-02/jrobocom-simple-gui-1.0.0-beta-02.jar), [core](http://search.maven.org/remotecontent?filepath=com/github/thehilikus/jrobocom/jrobocom-core/1.0.0-beta-02/jrobocom-core-1.0.0-beta-02.jar)  
and add them as external jars to your robot project's build path

## 3. Start developing your robot's banks
You are ready to start creating banks for your robot. Learn about a [Robot's structure](Robot structure)