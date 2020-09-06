This page is for the last bit of the planning where I'm not 100% sure how I'm going to do the stuff, so I'm writing about how I did it in this page. I will be constantly adding to this page so it will read in order of the events.

### Making the pipes a set distance apart. 
* In the make pipe function I am looking at the pipe[0].x and making sure the coins[currentCoin].x gets drawn the pipes[0].x plus the pipe constants distance between times 1.5 plus the coins radius. this means that it puts the coin in the middle of the next gap off the screen, which works perfectly, however I would like more than 1 coin on the screen at a time so I am going to try and make this happen. But I think I will need to change the way I do this because if i change the current coin variable when the front coin is halfway across the screen then the front coin will change as well which I don't want. 
* I basically just duplicated the code from the pipes but replaced pipes with coins and got that to work and then in the make coin function i had to make sure that when a new coin was added to the array its x was set to halfway between the pipes.
* I have now realised that in my plan I never actually talked about writing the score and lives on the game, so I'm going to do this.

### Writing the score