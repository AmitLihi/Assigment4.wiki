# ******Algorithm class******
<br>
Our main Algorithm of the pacmans game, which mainly checks for the main player the fastest way to his fruits with less interrupts in the way.
<br><br>
First we get into the "mainAlgo" function which basically responsible for route us to another functions :  meRout,cornerRout,fruitRout and algorithm. In the “Rout” functions we will get the information about which point “sees” which point and we will send this data to “algorithm” function.
<br><br>
“meRout” function will send to “checkBlocked” function so that the information about which point me can see will be gathered.
<br><br>
“cornerRout” function will send to “checkBlocked” function so that the information about which point each corner can see will be gathered.
<br><br>
“fruitRout” function will send to “checkBlocked” function so that the information about which point each fruit can see will be gathered.
<br><br>
“checkBlocked” function is responsible for checking if there is Black Rectangle obstacle between two points. It will send to “isBlocked” that will return the true if indeed the obstacle exists there.
“isBlocked” will also use “vertical” function that will return true if the current edge is vertical.
<br> <br>
“algorithm” function mainly returns the azimuth the player should go to. It routes us to another auxiliary functions: checkBlocked,distance,changePoint .
If the fruit is blocked by an obstacle we will send the information about which point “sees” which point to a class called “gameGraph”.
<br><br>
“gameGraph” is a class which with the help of Boaz ben moshe’s algorithm calculates the shortest path from a player to a fruit.
<br><br>
“changePoint” function is responsible of adding/subtracting from x/y so that the player won’t get stuck in the obstacle.
<br><br><br>
<img src="./example.png">
<img src="./example.png" width="250px" height="310px">
