# Exercise 04

## Logistics

__Grade:__ 2.5% of final grade (see grading guidelines at bottom)  
__Deadline:__ End of class on week of 23 October 2017.

### Submission

- You _must_ have your github repository link listed under your name on the [[People]] page so that we can see your work (otherwise you'll fail the exercise)
- You submit your exercises simply by _pushing_ them to github.com via GitHub Desktop so that they are visible online. 
- We will only consider changes timestamped _before_ the deadline.
- Your exercise must be in the [correct folder structure](https://github.com/pippinbarr/cart253-2017/wiki/CART253-File-Management) (e.g. this exercise should be in `exercises/exercise04/`)

## Exercise Focus

The focus this week is on understanding and using arrays, with the example of a simple artificial life system.

## Exercise Steps

0. Take the exercise code below and put it into a new Processing sketch called `exercise04` and place it in your `exercises` folder in your local repository. (Note that there are _two files_ this time, so you'll need to add a tab called `Griddie` and put the appropriate code in it too.)
0. __Commit__ this change with a message like "Started exercise 04"
0. Go through the code and make sure you understand how it works (run it too of course!), then __answer the QUESTIONS in the comments by writing your own comments below them__ to prove that you understand what is happening.
0. __Commit__ this change with a message like "Answered exercise questions".
0. __Add a new class_ that defines a new creature that will exist in the system and add some number of these creature in an array in the main program in the same way as the Griddies (make sure you update and display your new creatures)
0. __Commit__ this change with a message like "Added new creature" and a description of the creature.
0. If you haven't already, __make the new creatures interact with the Griddies__ in some way that you find interesting
0. __Commit__ this change with a message like "Added interaction between creatures" and a description of the interaction
0. Don't forget to __push__ your repository to github.com either at the end or throughout
0. __You're done__!

__Challenge__: Can you learn enough about arrays (or `ArrayList`s) to be able to add new creatures dynamically while the program is running? Can you then make your creature have 'babies' with the Griddies when they overlap? Can you set conditions based on energy to determine what kind of babies they have?

## Exercise Code

Now that we're dealing with object oriented programming, note that we will often have _multiple files_ for our exercises. As such, you'll see below we have code for two different files, `exercise04.pde` which is the main file, and `Griddie.pde` which is the Griddie class. You should create your program by pasting the `exercise04.pde` code into the main window, and then make a new tab called `Griddie` and paste the `Griddie.pde` code into that.

`exercise04.pde`:

```java
// Griddies
// by Pippin Barr
// MODIFIED BY: 
//
// A simple artificial life system on a grid. The "griddies" are squares that move
// around randomly, using energy to do so. They gain energy by overlapping with
// other griddies. If a griddie loses all its energy it dies.

// The size of a single grid element
int gridSize = 20;
// An array storing all the griddies
Griddie[] griddies = new Griddie[100];

// setup()
//
// Set up the window and the griddies

void setup() {
  // Set up the window size and framerate (lower so we can watch easier)
  size(640, 480);
  frameRate(10);

  // QUESTION: What does this for loop do?
  for (int i = 0; i < griddies.length; i++) {
    int x = floor(random(0, width/gridSize));
    int y = floor(random(0, height/gridSize));
    griddies[i] = new Griddie(x * gridSize, y * gridSize, gridSize);
  }
}

// draw()
//
// Update all the griddies, check for collisions between them, display them.

void draw() {
  background(50);

  // We need to loop through all the griddies one by one
  for (int i = 0; i < griddies.length; i++) {

    // Update the griddies
    griddies[i].update();

    // Now go through all the griddies a second time...
    for (int j = 0; j < griddies.length; j++) {
      // QUESTION: What is this if-statement for?
      if (j != i) {
        // QUESTION: What does this line check?
        griddies[i].collide(griddies[j]);
      }
    }
    
    // Display the griddies
    griddies[i].display();
  }
}
```

`Griddie.pde`:

```java
// Griddie
//
// A class defining the behaviour of a single Griddie
// which can move randomly in the window (within the grid),
// loses energy per move, and gains energy from overlapping
// with another Griddie.

class Griddie {
  // Limits for energy level and gains/losses
  int maxEnergy = 255;
  int moveEnergy = -1;
  int collideEnergy = 10;
  
  // Position, size, energy, and fill color
  int x;
  int y;
  int size;
  int energy;
  color fill = color(255,0,0);

  // Griddie(tempX, tempY, tempSize)
  //
  // Set up the Griddie with the specified location and size
  // Initialise energy to the maximum
  Griddie(int tempX, int tempY, int tempSize) {
    x = tempX;
    y = tempY;
    size = tempSize;
    energy = maxEnergy;
  }

  // update()
  //
  // Move the Griddie and update its energy levels
  void update() {
    
    // QUESTION: What is this if-statement for?
    if (energy == 0) {
      return;
    }
    
    // QUESTION: How does the Griddie movement updating work?
    int xMoveType = floor(random(-1,2));
    int yMoveType = floor(random(-1,2));
    x += size * xMoveType;
    y += size * yMoveType;
    
    // QUESTION: What are these if statements doing?
    if (x < 0) {
      x += width;
    }
    else if (x >= width) {
      x -= width;
    }
    if (y < 0) {
      y += height;
    }
    else if (y >= height) {
      y -= height;
    }

    // Update the Griddie's energy
    // Note that moveEnergy is negative, so this _loses_ energy
    energy += moveEnergy;
    
    // Constrain the Griddies energy level to be within the defined bounds
    energy = constrain(energy,0,maxEnergy);
  }

  // collide(other)
  //
  // Checks for collision with the other Griddie
  // and updates energy level
  
  void collide(Griddie other) {
    // QUESTION: What is this if-statement for?
    if (energy == 0 || other.energy == 0) {
      return;
    }
    
    // QUESTION: What does this if-statement check?
    if (x == other.x && y == other.y) {
      // Increase this Griddie's energy
      energy += collideEnergy;
      // Constrain the energy level to be within bounds
      energy = constrain(energy,0,maxEnergy);
    }
  }

  // display()
  //
  // Draw the Griddie on the screen as a rectangle
  void display() {
    // QUESTION: What does this fill line do?
    fill(fill, energy); 
    noStroke();
    rect(x, y, size, size);
  }
}
```

## Grading

Grading for exercises will consider the following categories equally:

- Runs and meets the specifics of the brief given
- Has the minimum required commits and commit messages asked for
- Is well commented (both original and new code) (see [[Exercise 00]] for examples of commenting). In this case this means answering the QUESTIONS in the code as well as commenting your new creature class well.
- Has good naming conventions for variables and functions (for new code added)
- Is well structured, with new code added in sensible places in a sensible form

Each element is equally weighted in your the grade for the exercise and will be graded as follows:

- Non-submission / Unacceptable
- Adequate
- Excellent