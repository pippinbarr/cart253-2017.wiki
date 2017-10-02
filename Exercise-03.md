# Exercise 03

## Logistics

__Grade:__ 2.5% of final grade (see grading guidelines at bottom)  
__Deadline:__ End of class on week of 9 October 2017.

### Submission

- You _must_ have your github repository link listed under your name on the [[People]] page so that we can see your work (otherwise you'll fail the exercise)
- You submit your exercises simply by _pushing_ them to github.com via GitHub Desktop so that they are visible online. 
- We will only consider changes timestamped _before_ the deadline.
- Your exercise must be in the [correct folder structure](https://github.com/pippinbarr/cart253-2017/wiki/CART253-File-Management) (e.g. this exercise should be in `exercises/exercise03/`)

## Exercise Focus

The focus this week is on understanding and using object oriented programming for organising code and continuing our work with 'physics'.

## Exercise Steps

0. Take the exercise code below and put it into a new Processing sketch called `exercise03` and place it in your `exercises` folder in your local repository. (Note that there are _two files_ this time, so you'll need to add a tab called `Bouncer` and put the appropriate code in it too.)
0. __Commit__ this change with a message like "Started exercise 03"
0. Go through the code and make sure you understand how it works (run it too of course!), then __comment the code__ to prove that you understand what is happening. Make sure you comment at the _top_ of every file to explain what it does, at the _top_ of each function to explain what it does, and then above any lines that need explaining (explain if statements and loops, for example, or maths or anything slightly complex)
0. __Commit__ this change with a message like "Commented exercise code".
0. __Change__ how the bouncer behaves when it hits a wall (maybe it could wrap around to the other side of the screen, maybe it could teleport to a random location, maybe it could move away at a different angle, ...)
0. Add __comments__ to your change and also include a comment that says __**CHANGED**__ so we can see where you've made changes
0. __Commit__ this change in GitHub Desktop with a __commit summary__ explaining how you changed the ball behaviour
0. __Add__ a new method to the `Bouncer` class that checks if the mouse is clicked in it and then changes it somehow (maybe it could move faster or slower when clicked, maybe it could teleport somewhere else, maybe it could change size). Add any _properties_ needed to make your new behaviour work. Make sure you add a `mouseClicked()` function to the main program and call the `Bouncer`'s new method from there.
0. Add __comments__ to explain your changes and include a comment that says __**CHANGED**__ wherever you made your changes
0. __Commit__ this change in GitHub Desktop with a __commit summary__ explaining the new behaviour
0. Don't forget to __push__ your repository to github.com either at the end or throughout
0. __You're done__!

__Challenge__: Can you make another class called something like `RandomMover` that has a shape that moves randomly around on the screen (not teleporting but choosing a random direction to move in)? Maybe you could have it move like the `Bouncer` but choose a new direction to move every few seconds?

## Exercise Code

Now that we're dealing with object oriented programming, note that we will often have _multiple files_ for our exercises. As such, you'll see below we have code for two different files, `exercise03.pde` which is the main file, and `Bouncer.pde` which is the Bouncer class. You should create your program by pasting the `exercise03.pde` code into the main window, and then make a new tab called `Bouncer` and paste the `Bouncer.pde` code into that.

`exercise03.pde`:

```java
color backgroundColor = color(200,150,150);
Bouncer bouncer;
Bouncer bouncer2;

void setup() {
  size(640,480);
  background(backgroundColor);
  bouncer = new Bouncer(width/2,height/2,2,2,50,color(150,0,0,50),color(255,0,0,50));
  bouncer2 = new Bouncer(width/2,height/2,-2,2,50,color(0,0,150,50),color(0,0,255,50));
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