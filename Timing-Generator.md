## Function
A Box is nearly all the time red.\
Sometimes the Box will become green for 2 seconds in which clicking the button will generate Energy.\
The earlier you click, the more energy you generate.
Your Ping gets calculated out of this equation, so players with a high ping, can use this generator too.

## Energy formula
t = Amount of time in ticks\
15000 - 10000*sqrt(t/15)
after that a value is multiplied\
The value gets incremented every succesfull time to a maximum of 8\
The value will be set to 1 if you dont click correct

## Timings
You have 1.5 Seconds for clicking on the Button, while the indication Box is green.\
The Box turns green after 5 to 15 seconds after the previous timing reset.

### Timing Reset
The timings will resets if one of the following things occur
* The green Box turn red without clicking
* While the Box is red the button is clicked