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

### Have the Game stop and be able to be restarted when the character dies
* I did this exactly how i thought i would, creating a new variable which is boolean on whether or not the game is running. This changes when the lives equal 0 and this sets off a new function called died which I'll explain shortly. I made another function called loop which calls draw and collision detection when the game equals true and then when it equals false it calls died. Died is a copy of the draw function with the movement stuff taken out, so it just draws whatever was left over and over without moving, this is good because it simulates that the game has stopped.

### Having a leaderboard
* I created the leaderboard by creating a new array called leaderboard, whenever the character died i pushed the score into the array and then sorted it so that the highest score was first in the array. This meant that when I actually wrote it i could just use a simple for loop and write scoreboard[i] which was super easy. Then I wrote scoreboard above this and press R to restart underneath.

I had planned to bring images in at this point but I don't think I should yet. I'm going to bring audio in first and then images.

### Bringing in audio
* I went to a [website](https://www.101soundboards.com/boards/10178-flappy-bird-sounds) which had a bunch of different sounds and found the sounds from the original flappy bird game, from here i downloaded them and used quicktime player to cut them shorter to ensure they would play properly in the game. I then put them in the audio folder in the folder for my game and wrote a few lines of code to bring them in.
* I created new variables for each different type of sound and set them all to "new Audio();", this meant that the variable knew it was going to be a piece of audio. Then i wrote the variable name.src and write a path from the js file to the audio file. Then i went to the piece of the code where i want the audio to play and wrote the variable name.play();. 

### Bringing in images
* I used a pixel editor to create images for each element of my game, this was the pipes, the bird, the coins and the obstacles. However after some feedback i decided to change to a bat flying through a cave rather than completely copying the aesthetic of the original flappy bird. So the character is a bat, the pipes are rock looking things and the obstacles are dangerous pockets of gas.
* After creating these images, I used texture packer to turn them into sprite sheets which I then imported into my game and wrote bits of code to grab the certain part of the image I needed and display it where I wanted it. This meant changing the collision detection for everything and adding an animation code for the bat
* I did the animation simply by using timeouts which is like a delay and I used these in a way which simulated animation.

### Switching images
* To switch out the images i simply changed the files and then changed the source for that image file and adjusted the part of the code which grabbed the specific part of the image that I wanted.

### Creating a start screen
* I just made a new boolean variable asking if the game had been started or not then in my loop which runs the game I added a new if statement which read if the game had been started or not, if it had not been started I had it run a new function called start screen in which was all the code to draw the start screen. This was just a series of writing words and drawing a few images of the obstacles and the fruit.

### Have the leaderboard have usernames
* When the user dies and the score is added into the leaderboard and then sorted, I changed this to create a variable called user which gets set to a prompted input with the tex t"What is your name", this comes up as a box inthe window where the user can type into and I then set this input to the user.name, and set the user.score to the current score.
