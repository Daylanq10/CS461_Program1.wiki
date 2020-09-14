For this programming assignment we were given an a text file of adjacent cities in Kansas and another text file with these cities given coordinates and were were told to use best first to find the best fit path from a start to a destination. The program was written in Python and can be found in the Code section by this link https://github.com/Daylanq10/CS461_Program1/blob/master/Best-First_GPS.py

The first issue I ran into was the fact that the adjacent cities file had a lot of cities that were not included in the listing but were found within another cities adjacent. So the first step was to allow these cities to have a location with their own corresponding adjacent cities.  In the end I had an even amount of cities listed in the adjacent cities file as I did in the coordinates file.

![](https://github.com/Daylanq10/CS461_Program1/blob/master/data_info%20copy.jpg)

Included in the page I will give an example of the program running.  I will also include my code for the best first search function as I have set it up to take care of local max/min errors and also allow for backtracking.

![](https://github.com/Daylanq10/CS461_Program1/blob/master/example.jpg)

![](https://github.com/Daylanq10/CS461_Program1/blob/master/best_first.jpg)