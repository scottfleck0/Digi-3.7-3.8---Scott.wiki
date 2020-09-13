This page is for the last bit of the planning where I'm not 100% sure how I'm going to do the stuff, so I'm writing about how I did it in this page. I will be constantly adding to this page so it will read in order of the events.

### Making the pipes a set distance apart. 
* In the make pipe function I am looking at the pipe[0].x and making sure the coins[currentCoin].x gets drawn the pipes[0].x plus the pipe constants distance between times 1.5 plus the coins radius. this means that it puts the coin in the middle of the next gap off the screen, which works perfectly, however I would like more than 1 coin on the screen at a time so I am going to try and make this happen. But I think I will need to change the way I do this because if i change the current coin variable when the front coin is halfway across the screen then the front coin will change as well which I don't want. 
* I basically just duplicated the code from the pipes but replaced pipes with coins and got that to work and then in the make coin function i had to make sure that when a new coin was added to the array its x was set to halfway between the pipes.
* I have now realised that in my plan I never actually talked about writing the score and lives on the canvas, so I'm going to do this.


### Making the coins add to the score
* I built collision detection for the coins very similarly to the pipes, first checking the x axis then the y axis and if it all lines add i added the coins value onto the score. I used a for loop pretty much exactly the same as the the one for the pipes, checking both axis and then changing the score by the value of the coin. Also in the pipes bit of the collision detection, instead of using a bad collision variable, I just changed the lives to 0, as teh pipes kill the character instantly, where as the other obstacles will just lead to the character losing 1 life.

### Writing the score
* To write the score i just used a stroke text and gave a white border and then a filltext which was black, this was because I want the words to be black but when they are on top of the pipes they aren't visible, but when the white border is given, they are visible on the black pipes.

### Creating the floating objects
* This was very similar to the pipes. I created an empty array and then pushed variables into it which grabbed a random y value so it sat in a random place on the y axis, and then an x variable which lines it up with the rightmost coin. I also gave it a random height and width so that the obstacles are different each time. Then to draw them i just ran a for loop almost identical to the pipes one but with different parameters for when to make a new obstacles etc. 