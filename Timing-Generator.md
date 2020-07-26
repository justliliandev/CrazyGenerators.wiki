## Function
Sometimes a button will appear at random locations.\
This button creates energy for you.\
The earlier you click, the more energy you generate.\
Your Ping gets calculated out of this equation, so players with a high ping, can use this generator too.

## Energy formula
t = Amount of time in ticks\
15000 - 10000*sqrt(t/15)
after that a value is multiplied\
The value gets incremented every succesfull time to a maximum of 8\
The value will be set to 1 after each unwanted timing reset!

## Timings
You have 1.5 Seconds for clicking on the Button.\
The Button appear after 5 to 15 seconds after the previous timing reset.

### Timing Reset
The timings will resets if one of the following things occur
* The Button vanish without getting clicked. This will also result in an multiplier reset
* The Button gets clicked