# App21-06: Zuul Game - Console Application
*[IntelliJ Ultimate IDEA IJ-App06-Zuul Project](https://github.com/BNU-CO452/BlueJ-Apps)*

## Description (10 Marks )

You assume the role of a Soviet Pilot.

After receiving your state training and being sent over to a stronghold near an on-going conflict between the Red Army(You) and a collection of rebels.

You are on your first flight patrol and begin to slowly veer off your assigned flight path.

Before you know it- you’ve been hit and you find yourself nose-diving into the sands you were once flying over.

You awake to find yourself surrounded by debris.

You must find yourself a flare to help signal your recovery, but it’s easier said than done.

The rebels are in the area trying to find the downed pilot so your journey won’t be easy.





This game is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
  
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)     
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)      
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://grack.com/demos/adventure/)

## User Requirements (10 Marks)
*The student should replace the general user requirements below with a full set of specific user requirements of their chosen game* 

You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 locations.  
The game prototype must include the following new features:-
1. Add a Player object with status including 2 attributes such as energy level and a score.
2. A set of Items that the player can pick up and use (minimum of 4) **
3. A Map object that contains a set of at least 8 interconnected locations
4. An increased set of recognised commands (minimum of 2 additional commands)
5. A clear single objective with a way of winning the game, and losing the game.
6. A Working battle sequence
7. Functioning inventory
8. Working health feature
9. Working Enemies
10. A Collectable item

Students can work in teams of 2 for this application.

## Zuul Locations (10 Marks)
*The student should replace this simple diagram to show how all the locations in the new game connect*
![Zuul Starting Locations](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app216-zuul2%20-%20REAL/Game%20Designs/MAP2.PNG)
***Note, Area Lake and Crash do have a link, however I unfortunately set the line colour to white.

## Software Design (20 Marks)

### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 

![Use Case Diagram](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app216-zuul2%20-%20REAL%20-%20Copy2/Game%20Designs/UML%20ACtor.PNG)  

### UML Class Diagram (20 marks for 10 classes)
![UML Class Diagram](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app216-zuul2%20-%20REAL%20-%20Copy2/Game%20Designs/ClassDiagram.PNG)

The design must be an extension of this basic design which is based on the [Command Design Pattern](https://refactoring.guru/design-patterns/command).
Using this pattern each **Command** is a kind of **ZuulCommand** (inheritance) and is responsible for executing that command.

![Basic Design](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App21-06%20Classes.jpg)

*The student should include a more detailed Class Diagram *
![UML Class Diagram](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app216-zuul2%20-%20REAL%20-%20Copy2/Game%20Designs/ClassDiagram.PNG)

## Black Box Testing (20 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | To print welcome screen | Input none | Print welcome screen | As Expected | | 
| 02 | To pause until input is given | Input any | Continue to backstory | As Expected | | 
| 03 | To print backstory | Input none | print backstory | As Expected | |           
| 04 | To name the player  | SENTRY given as name | To display input name | As expected | |    
| 05 | To input letter at Trait section | Letter input instead of number | Disregarded input | As expected  | |    
| 06 | To pick trait1 | Input 1 | Continue and print 'masochist' message | As Expected | |   
| 07 | To print given name | Input none | To print players given name | As Expected | |   
| 08 | To print scenario | Input none | to print scenario | As Expected | |   
| 09 | To print Stats | Input STATS | print player stats | As Expected | |   
| 10 | To go NORTH | Input 'go north' | send player north | As Expected | |   
| 11 | To initiate battle | Input after 'go [location' | to initiate a battle | As Expected | |   
| 11 | To display display random enemy | Input none | to print a random enemy name | As Expected | |   
| 12 | To Attack enemy | Input 1 | Display attack screen | As Expected | |   
| 13 | To eat ration | Input 2 | Increase health | As Expected | If health at 5, no change witnessed- ration doesnt -1 |   
| 14 | To escape | Input 3 | display 'escape' attempt screen | As Expected | |   
| 15 | Go elsewhere from Market | Input 'go abcd' | 'There are No exits' | As Expected*** | Runs a battle sequence but displays |   
| 16 | Take any item available | Take [x] | Takes item and removes it from area | Fails | No logical response, feature removed? |   
| 17 | To see if XP changed | Input Stats | Reveal a change in XP | As Expected | |   
| 18 | To use Flare | Input FLARE | Flare Sequence initiated | As Expected | |   
| 19 | To end/quit | Input 'quit' | Game ends | As Expected | |   
  
[Tests 1-8](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app216-zuul2%20-%20REAL%20-%20Copy2/Game%20Designs/Tests%201-8.txt)

[Tests 8-14](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app216-zuul2%20-%20REAL%20-%20Copy2/Game%20Designs/Tests%208-14.txt)

[Tests 14-20](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app216-zuul2%20-%20REAL%20-%20Copy2/Game%20Designs/Tests%2014-20.txt)
 
## Game Walkthroughs (Testing 40% of total)

*To test the game the student must produce one example walkthrough of playing the game such as the one shown below, and demonstrate a walkthrough live.
These walkthroughs should include*

1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Example Game](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-01.jpg)

## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 5 issues and a total of 10 issues*

-----------------I Worked Solo-------------------------
----------Un-githubbed issues include------------------
(1) Problems with integrating pre-created code (gamelogic into game) --Fixed
(2) Enemy would deal negative damage --Fixed
(3) Locations not connecting properly --Fixed
(4) Take Command just inconsistent --Attempted to fix, ultimately declined
(5) Flare command not running when called --Fixed, deleted, re-implemented and fixed again.
(6) Player.name not being presented accordingly --fixed
(7) Game not ending after death/completion -- partially corrected
(8) Game itself crashing?? --Graphics driver needed update
(9) Some kwazy stuff with static/non-static methods -- somewhat fixed
(10) Rations broke, not -1'ing -- still brokey

## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*

- For the take command to actually work
- For the Rations to decrease when used
- Buggy death sequence needs to be repaired
- Some sort of Map to let the user know where they are going
- Extensive gameplay to added, the game itself seems lack-luster- maybe a boss battle, more scenic action?