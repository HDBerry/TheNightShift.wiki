Because all interactions are through the GUI, here are all the tests we have implemented:

Character.java
* Created a character with all stats set to zero

Expected: Strength, Reflex, Intelligence, Perception, Dexterity, and Luck were all set to zero

Result: Pass

Items.java
* Populates the list using items.txt 

Expected: populates list with the Name of the item, the weight and the value

Result: Pass

*************************
Dice.java
* Called Dice.roll() to see if the value was between 3 and 18. I received a 12. I repeated this test 10 more times, getting a 4, 7, 15, 13, 10, 18, 4, 6, 9, 12. The test is successful. 

Garage.java
* I created a new character. Went into the house, then to the kitchen, and then into the garage. It displayed the 3 messages that it is supposed to display. You are told what room you are in, what you see initially, and what other doors may be in the room. 


***************************
Navigation testing and Character persistence testing - Dustin

After creating a new Character test, using the GUI, the room navigation was tested as follows:

-> (input)
<< (output)

********************

** create character test (default stats)
<< updated room description to outside

-> help
<< help menu

-> go onto the roof
<< rand navError

-> go inside the house
<< updated description to living room
<< updated history with room exits

-> help
<< help menu

-> exit


** load character test
<< living room description loaded
<< updated history with room exits

-> go to neverland
<< random navError

-> go to basement
<< updated room description to basement

-> go kitchen
<< random navError

-> save
-> exit


** load test character
<< updated room description to basement

-> go living
<< update room description to living room
<< updated history with living room exits

-> go bedroom
<< updated room description to bedroom

-> go to basement
<< random navError

-> go to kitchen
<< updated room description to kitchen

-> go to garage
<< updated room description to garage

-> save
-> exit

** load test character
<< updated room description to garage.

*******************************************************************************
- all rooms tested, can only access rooms based on the current room you are in.
- character persistence saves the location and state of your character

Errors - some rooms do not show exits, minor error
* implement exits for every room.
*******************************************************************************

-----

Command Line - Connor Nelson

=====

* Load existing (or create new) character

* Type roll into command line

Expected: The dice should be rolled 3 times, the console should output the combined total of the rolls, the command line should be locked during the rolls
Result: Pass

* Type clear into command line

Expected: The command line should have no text except the upper "Command History"
Result: Pass

* Type help into command line

Expected: The command line should list out a few basic commands
Result: Pass

* Type exit into command line

Expected: The GUI should close and the program should end
Result: Pass

=====

* Create new character with default stats, but only 5 strength
* Type "level strength 2" into command line

Expected: Strength should be 7 in the upper right, Exp should be 3
Result: Pass

-----

*******************************************************************************

-----

GUI Test - Kunal Lanjewar

=====
* Create new character via GUI.
  Result: Passed

* Set Name and attributes such as Strength, Reflex, Etc.  
  Result: Passed

* On Stats page, Dexterity points are not aligned. 

* Enter Room by command go Kitchen, or room name.
  Result: Passed

* Roll command rolls dice and should show dice rolling.
  Result: Passed

* Incorrect go command display "You can't go that way message" 3 time.
  Result: Failed
 