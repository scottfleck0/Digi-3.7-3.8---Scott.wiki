# Planning:
## What do I need to do?
* Create a skeletal html, js, css file structure with images and audio folder too
* Create a basic html, css and js skeleton with all files linked together
* Draw the sky and the ground as plain colours, blue and green respectively
* Draw a character which for a start will just be a circle
* Make the character fall with the effect of gravity (speeding up exponentially)
* Make the character stop falling when it hits the ground
* Have the player be capable of making the character jump
* Create 1 set of pipes
* Make those pipes move
* Make the pipe loop around with a new position of the gap
* Have collision detection for the pipes
* Have there be more pipes at a set distance apart
* Create a score and the coins
* Create lives and the Obstacles
* Have the game run on a game variable with the posibility to stop and restart when you die
* Create a leaderboard which takes the top 5 scores and displays them. Asking for the players name if they meet the requirements to be on the leaderboard

## How will I do this?
### Create a skeletal html, js, css file structure with images and audio folder too
* Create an empty folder called "HTML game assessment"
* Open this folder in atom
* File - new file, when in this file save as flappy-bird-ish.html
* Do this 3 times, first as flappy-bird-ish.html, then as flappy-bird-ish.js, and then as flappy-bird-ish.css
* Then click file - add project folder - new folder and do this twice, calling one folder audio and one folder images

### Create a basic html, css and js skeleton with all files linked together
* In the html file, create html tags
* Within the html tag write a head tag
* Within the head tag link the css file and the js file
* Within the head tag create a title tag, within this have "Flappy Bird-ish"
* Under the head tag, within the html tag, create a body tag
* In this body tag, draw the canvas with the height and width in this tag also give it an id so that it's able to be called in the js file.
* Test that everything is connected by changing the background colour of the body tag in the css file and doing a console log in the js file.

### Draw the sky and the ground as plain colours, blue and green respectively
* Remove the console log testing code from the js file, and make 2 constants
* Call these CVS and CTX for canvas and context respectively
* Use get element by id to grab the canvas from the html file and bring it into the js file so we can us it and draw on it
* Use canvas.getContext for the CTX and give it 2d context
* From here draw a rectangle which is drawn at 0, 0, and is height and width of the canvas, make this the sky colour
* Then draw another rectangle which is at the floor height and is the entire width of the canvas and colour it the ground colour
* Test that this works by opening the html file in google chrome and ensuring that the ground and sky has been drawn

### Draw a character which for a start will just be a circle
* Create a character variable which has an x and y position, and a radius
* Use draw arc and context.fill this is filled with (x position, y postition, radius, starting angle, ending angle) fill these variables with the characters variables, for starting and ending angle use 0 and pi * 2. This is because drawArc() works in radians which means that 0 and pi*2 work to make a full circle
* Fill this with the character colour
* Test that this worked by opening the html file and then seeing if the circle was drawn how it was expected to

### Make the character fall with the effect of gravity (speeding up exponentially)
* Within the character variable, create y_velocity, set to 0 as the character is stationary for a start 
* Create a seperate variable called gravity, set this to 1 for a start and then adjust accordingly
* Make a function called draw
* Move the code written to draw the background and character into this function and have it at the top of the function
* Under this, have the characters y velocity be changed by gravity, and then under this, change the characters y position by the y velocity
* Under this write a request animation frame to recall the draw function so it creates a loop
* Then at the very bottom of the js file, call the draw function and this should initiate the loop automatically
* Test that this works by opening the js file, it should run automatically and the character should fall at an ever-increasing speed

### Make the character stop falling when it hits the ground
* Use an if statement who's condition is if the characters y is smaller (sitting higher on the screen) than the floor height
* Take the piece of code which changes the characters y position by the y velocity and put it in the part of the if statement which runs if the condition is true
* In the part of the condition which runs if the condition is false, write a line that sets the y velocity back to 0, this should stop the character from falling.
* To test this step, set the characters y to a position in the sky. This will indicate that the program has detected that the character has fallen to the ground

### Have the player be capable of making the character jump
* Add a controller variable and within this variable have:
* A variable called "space" which will eventually be the keystate
* A variable called keystate which is set to true if the event type is "keydown"
* then use a switch statement which deals with the event.keycode
* If the case is 32 (keycode for space bar in javascript), set the up variable to keyState
* Then in the draw function, create another if statement whos condition is if "controller.up === true"
* If this condition is true then change the characters y velocity to a negative integer which makes the jump smooth
* Test this by running the program and trying to make the character jump, it should jump up and slow down before beginning to fall again

### Create 1 set of pipes
* Create 2 variables, one called pipes, set it to "[]" (this makes it an empty array), and one called pipe, which will be an empty variable for now.
* Make a new function called makePipe
* In this function, create a variable and call it pipe, within this variable make an xPosition, a width, a topY and a gapHeight
* Make the top y 100 for a start and the x canvas.width - 50. This way it will be visible while we get it drawn
* Run the make pipe function just before the draw function is called at the bottom of the document, this will mean there is a pipe made already for the first time the draw function is called
* Then in the draw function, create a for loop which loops around the same amount of times as the length of the pipes array, "for(var i = 0, i < pipes.length, i++)"
* Every time this loops around draw 2 rectangles. 1 at (pipes[i].x, pipes[i].topY) and with the dimensions of (pipes[i].width, - pipes[i].topY), the other at (pipes[i].x, pipes[i].topY + pipes[i].gapHeight) and with the dimensions of (pipes[i].width, canvas.height - pipes[i].topY - gapHeight)
* This should draw a set of pipes 50 pixels in from the right of the screen and the top of the gap should be 100px from the top, test by running the code and checking that it drew properly

### Make those pipes move
* At the end of the for loop, add a line of code which says "pipes[i].x -= 1", this will change the x position of the pipes by -1 each time it loops around and will simulate movement.
* Test this by running the code and checking that the pipes move, if they do move then go back to the makePipe function and when it makes the x position set it to just canvas.width rather than canvas.width-50. This will mean that it draws it just off the edge of the screen so that it cannot be seen and appears to move onto it rather than just appear.

### Make the pipe loop around with a new position of the gap
* In the for loop for the pipes, where the piece of code to change the x position is, put an if statement around it and have it so that if the condition is true then "pipes[i].x -= 1"
* if the condition is false then "pipes[i].x = canvas.width"
* Make the condition " if(pipes[i].x > 0)".   This basically means if the pipes x position is bigger than 0, so not off of the left of the screen, then move it by 1 to the left. If it does go off then make the x canvas.width. This puts it back where it started creating a loop
* To change the position of the gap I need another function which makes a random number between minimum and maximum integers. So make a function called "randomValue(min, max)". Min and max in the brackets mean that when I call it I can give min and max values to generate a number between
* Then in this function have a line which reads "return Math.random() * (max - min) + min". "Math.random()" gives a random value between 0 and 1, including 0, not including 1, if we multiply that by max - min and then add the minimum back on, it gives us a random number in the range between minimum and maximum. This function can be used to give a random y position of the gap in the pipes
* First of all I need to decide on a min and max height of the gap, I think about 30 px will be good but this might be changed. At the top of the page, create 2 variables underneath the pipe, one called "maxPipeHeight", and the other called "minPipeHeight"
* Set minPipeHeight to 30, and maxPipeHeight 30 + gapHeight
* Now in the make pipe function, when setting the topY, set it to "randomValue(minPipeHeight, maxPipeHeight)". This sets the top of the gap to a random position between the minimum and maximum pipe heights.
* Then in the draw function where the code for drawing the pipes is, in the if state for if the pipe goes off the screen, instead of setting the pipes[i].x to canvas width, remove that line and replace it with pipes.shift so that it removes that pipe from the array. Then call the makePipe function, this will make a new pipe with a random position of the gap.
* Test that this works by having the program run and watching to see if the gap changes to a random location between 30 from the top and 30 from the bottom.

### Have collision detection for the pipes
* Make a variable at the top of the page which is called badCollision, this will be a boolean variable, set it to false for a start. I'm calling it badCollision because eventually there will be a good collision for coins and the like
* Create another function which is called collisionDetection
* Create a for loop which loops around the same number of times as the length of the pipes array
* In this loop have an if statement with the conditions:
* character.x + character.radius > pipes[i].x
* character.x - character.radius < pipes[i].x + pipes[i].width
* these first two bits will check if the character is within the x values of the pipes. if this is false then return, if this is true then create another if statement with the conditions:
* character.y - character.radius < pipes[i].topY
* character.y + character.radius > pipes[i].topY + gapHeight
* If these are true, then set the variable badCollision to true, if false then return

### Have there be more pipes at a set distance apart
* Create a new input in the pipe constants constant which will be "SPACEBETWEENPIPES", set this to 200 for a start but it might change
* In the draw function where it draws the pipes, where it checks if the pipe is on or off the screen to move the pipe, instead of saying if the pipes x is smaller than -pipes width, have the condition be if the pipes[i -1].x is smaller than the canvas width minus the distance betwee  then make a new pipe. This will read the x position of the pipe 1 before it in the array and check whether it is this distance apart
* Test this by running the code, it should make more pipes when the previous pipe is the space between pipes off the screen

### Create a score and the coins
* Create a new variable called Score, have this set as 0 for a start.
* Create a new constant called FLOATCONSTS which will contain the constants for all floating items, in this create a MINY and a MAXY which will be 50 and floorheight - 50.
* Create a new array called coins, have 3 entries in this list, 3 variables called coin1, coin2, coin3. Within these variables have a variable called score, set it to 1, 5, and 10 respectively. Give them each a radius, 30, 20, and 10 respectively so that the one worth more points is harder to get. Also have a colour in each one, bronze silver and gold respectively, and an x and a y for each which x will be the canvas width + the radius and y will be a random value between the floating constants miny and maxy
* In the draw function, write this code to draw the coin
  CTX.beginPath();
  CTX.arc(coins[i].x, coins[i].y, FLOATCONSTS.RADIUS, 0, Math.PI * 2);
  CTX.fillStyle = coins[i].colour;
  CTX.fill();
* Make a new variable at the top of the screen called currentCoin, don't give it a value for a start
* Write an if statement who's condition is if (pipes[0].x = spacebetweenpipes/2), then if thats true then set the currentCoin variable to a random value between 0 and 2.
* Take the i from the for loop and replace it with the current coin variable so that it draws the coin which is currently selected.
* Create a new constant called OBJSPEED, set it to 3 which is what the pipes are moving at at the moment, change the bit of code which moves the pipes to -= OBJSPEED rather than -= 3
* Write an if statement under the bit that draws the coin and have its condition be if coins[currentCoin].x > 0, if its true then coins[currentCoin].x -= OBJSPEED. Then in the else bit change the coins[currentCoin].x to the CVS.width + coins[currentCoin].radius
* Test this to see if it draws the coins and it stays the same all the way accross the screen and then changes when it loops back.

## From this point...
From this point I don't know exactly how I'm going to code it, but I know I can do it. So I'm going to carry on with planning but be more basic and create a new wiki page which will explain, more in depth, the way I do it, and the cards in the projects will also be a lot more broad.

### Make the coins a set distance apart
* This will be somehow linked to the pipes array and it will check the pipe in front of it to make sure it is far enough behind it and the one behind to make sure it is far enough in front of it

### Make the coins add to the score
* I will make collision detection for the coins similarly to the pipes and in the pipes collision I will have the lives go to 0 when the pipes are hit.

### Write the score and lives and having them be effected when collisions are detected
* This will be very straight forward, just writing words on the canvas

### Create the other floating objects
* The other floating objects will just be red squares but will eventually be images. The way I make these will be very similar to the coins.
* I may end up making an array with all the coins and floating obstacles in it but for now I'm going to try with 2 seperate arrays as it will be more understandable when coding. 
* The I will draw these with a for loop probably.

### Make the collision detection for all the floating objects
* This will be almost exactly the same as the collision detection for the pipes, except the contact will add points or remove lives. 
* So I will need to write a bit of code which write the score, this will be in the top right, and a piece of code which writes the lives, starting at 3 and reducing by 1 if a floating obstacle is hit, and depleting completely to 0 if a pipe is hit.

### Have the Game stop and be able to be restarted when the character dies
* I'll take the request animation frame for the draw loop out of the draw function and bring it down to a new if statement whos condition is based on a new boolean variable which will be called game. If game = true then re call the the draw function. This will need to be in a new function which i will call loop. It will be called at the bottom of itself so it loops around all the time.
* If game = false then it will stop running, and I want a leaderboard but thats a job for later. For now I will just have it to be able to be restarted using the R key. To do this I'll add a similar thing in the controller that I have for the spacebar, but instead for the R key
* The game variable will be changed to false when the lives = 0.

### Then get the leaderboard going
* This will be done through a function which, at the end of each game, will check to see if the score is bigger than any of the 5 scores on the board. If it is it will put itself in its correct spot and the lowest score will be removed.

### Now bringing the images in
* I think i should be able to do this, I'm going to create the images in a pixel drawer and keep them relatively close to a square, this will make the collision detection etc easier, they'll also have a transparent background.
* I will then need to change a lot of stuff regarding the width and height and the way things are drawn now that everything will be images rather than just rectangles and circles. This will be tedious but definitely doable

After this the game should be fully functional so it will just be fine tuning and testing and maybe deciding to put other elements in but I think this will be complete