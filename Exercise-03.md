# Exercise 03

## Logistics

__Grade:__ 2.5% of final grade.  
__Deadline:__ End of class on week of 9 October 2017.

### Submission

- You _must_ have your github repository link listed under your name on the [[People]] page so that we can see your work (otherwise you'll fail the exercise)
- You submit your exercises simply by _pushing_ them to github.com via GitHub Desktop so that they are visible online. 
- We will only consider changes timestamped _before_ the deadline.
- Your exercise must be in the [correct folder structure](https://github.com/pippinbarr/cart253-2017/wiki/CART253-File-Management) (e.g. this exercise should be in `exercises/exercise03/`)

## Exercise Focus

The focus this week is on understanding and using object oriented programming for organising code and continuing our work with 'physics'.

## Exercise Steps

0. Take the exercise code below and put it into a new Processing sketch called `exercise02` and place it in your `exercises` folder in your local repository.
0. __Commit__ this change with a message like "Started exercise 02"
0. Go through the code and make sure you understand how it works (run it too of course!), then __comment the code__ to prove that you understand what is happening. __Note:__ This time you don't need to comment _every_ line. Instead, make sure you comment at the _top_ of the program to explain what it does (generally), at the _top_ of each function to explain what it does, and then on any lines that need explaining (perhaps if statements, for example, or anything slightly complex)
0. __Commit__ this change with a message like "Commented exercise code".
0. __Change__ how the ball reacts to hitting the paddle (maybe it could go faster, maybe it could change colour, maybe it could become invisible, maybe it could go in a random direction, ...)
0. Add __comments__ to your change and include a comment that says __**CHANGED**__ so we can see where you've made changes
0. __Commit__ this change with an explanation of how you changed the ball behaviour
0. __Add__ a new loop anywhere in the code that changes how the game looks (maybe it draws multiple paddles up the screen based on the 'real' one, maybe it draws the paddle so it's made out of lots of little rectangles of different colours, maybe it draws multiple balls on the screen only one of which is the real one, ...)
0. Add __comments__ to your change and include a comment that says __**CHANGED**__ wherever you made your changes
0. __Commit__ your change with an explanation of how you used the loop
0. __Add__ a new function to the program that checks some new situation for the ball (like `handleBallOffScreen()` does for example) and reacts to it (maybe it checks which quadrant of the screen the ball is in and sets its colour based on that, maybe it sets the ball's velocity based on how many times it has hit the paddle [you would need a new variable to track the number of hits for this!], ...). Make sure you __call__ the function from the the `updateBall()` function.
0. Add __comments__ to your change and include a comment that says __**CHANGED**__ wherever you made your changes
0. __Commit__ your change with an explanation of the function you added
0. Don't forget to __push__ your repository to github.com either at the end or throughout
0. __You're done__!

__Challenge__: Can you add a scoring system to the game? What should the player get points for? How do you track the points? How could you display the score? With text at the top? In a more creative way?

## Exercise Code

Now that we're dealing with object oriented programming, note that we will often have _multiple files_ for our exercises. As such, you'll see below we have code for two different files, `exercise03.pde` which is the main file, and `Bouncer.pde` which is the Bouncer class. You should create your program by pasting the `exercise03.pde` code into the main window, and then make a new tab called `Bouncer` and paste the `Bouncer.pde` code into that.

`exercise03.pde`:

```java
color backgroundColor = color(200,50,50);
Bouncer bouncer;
Bouncer bouncer2;

void setup() {
  size(640,480);
  background(backgroundColor);
  bouncer = new Bouncer(width/2,height/2,2,2,50,color(255,0,0,50),color(0,0,255,50));
  bouncer2 = new Bouncer(width/2,height/2,-2,2,50,color(0,255,0,50),color(255,0,255,50));
}

void draw() {
  bouncer.update();
  bouncer2.update();
  bouncer.draw();
  bouncer2.draw();
}
```

`Bouncer.pde`:

```java
class Bouncer {
  
 int x;
 int y;
 int vx;
 int vy;
 int size;
 color fillColor;
 color defaultColor;
 color hoverColor;
 
 Bouncer(int tempX, int tempY, int tempVX, int tempVY, int tempSize, color tempDefaultColor, color tempHoverColor) {
   x = tempX;
   y = tempY;
   vx = tempVX;
   vy = tempVY;
   size = tempSize;
   defaultColor = tempDefaultColor;
   hoverColor = tempHoverColor;
   fillColor = defaultColor;
 }
 
 void update() {
   x += vx;
   y += vy;
   
   handleBounce();
   handleMouse();
 }
 
 void handleBounce() {
   if (x - size/2 < 0 || x + size/2 > width) {
    vx = -vx; 
   }
   
   if (y - size/2 < 0 || y + size/2 > height) {
     vy = -vy;
   }
   
   x = constrain(x,size/2,width-size/2);
   y = constrain(y,size/2,height-size/2);
 }
 
 void handleMouse() {
   if (dist(mouseX,mouseY,x,y) < size/2) {
    fillColor = hoverColor; 
   }
   else {
     fillColor = defaultColor;
   }
 }
 
 void draw() {
   noStroke();
   fill(fillColor);
   ellipse(x,y,size,size);
 }
}
```

## Grading

Grading for exercises will consider the following categories equally:

- Runs and meets the specifics of the brief given
- Has the minimum required commits and commit messages asked for
- Is well commented (both original and new code) (see [[Exercise 00]] for examples of commenting)
- Has good naming conventions for variables and functions (for new code added)
- Is well structured, with new code added in sensible places in a sensible form

Each element is worth 20% of the grade for the exercise and will be graded as follows:

- You get 0% for non-submission or failure or poor attempt
- You get 10% for clear effort and some success
- You get 20% for meeting the requirement