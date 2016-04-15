Because all interactions are through the GUI, here are all the tests we have implemented:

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