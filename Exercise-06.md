# Exercise 06

## Logistics

__Grade:__ 2.5% of final grade (see grading guidelines at bottom)  
__Deadline:__ 11:59PM on the day of class on week of 6 November 2017.

### Submission

- You _must_ have your github repository link listed under your name on the [[People]] page so that we can see your work (otherwise you'll fail the exercise)
- You submit your exercises simply by _pushing_ them to github.com via GitHub Desktop so that they are visible online. 
- We will only consider changes timestamped _before_ the deadline.
- Your exercise must be in the [correct folder structure](https://github.com/pippinbarr/cart253-2017/wiki/CART253-File-Management) (e.g. this exercise should be in `exercises/exercise06/`)

## Exercise Focus

Combining the idea of image processing with the webcam to track information (the current example uses the brightest pixel) and to use that information to create interaction (in this case with Bouncers)

## Brief

The example code gives you a basic webcam processing loop to establish the brightest pixel in the video feed each frame. Currently it just draws an ellipse at that location. It also creates 10 Bouncers to move around on the screen. From this, create some way to interact with the Bouncers using the webcam. You can keep the idea of the "brightest pixel" (consider that you could move it around intentionally with a torch in a dark room for instance), or you can implement some other kind of input (like how much red is in the image or the reddest pixel or something else). You can keep the idea of interacting with Bouncers (e.g. changing their velocity, colour, size, something else), or you can implement some other kind of thing to play around with (e.g. Pong controlled by light?).

## Exercise Steps

Because there isn't a set of steps to follow you should just make sure to follow the basic process of using Git to track your work:

0. Come up with an idea for part of your program
0. __Write some code__ that achieves that and __comment it__ clearly
0. __Commit__ this code with a __message that describes what you added__
0. __Push__ your changes at regular intervals
0. Repeat

Then at the end (or throughout), don't forget to __push__ your repository one last time to github.com

Don't write your entire exercise and then submit. You can't have _too many_ commits. You _can_ have too few.

## Template code

`exercise06.pde`:

```java
// Exercise 06
//
// Using the webcam as input to play with Bouncers.

// Import the video library
import processing.video.*;

// The capture object for reading from the webcam
Capture video;

// A PVector allows us to store an x and y location in a single object
// When we create it we give it the starting x and y (which I'm setting to -1, -1
// as a default value)
PVector brightestPixel = new PVector(-1,-1);

// An array of bouncers to play with
Bouncer[] bouncers = new Bouncer[10];

// setup()
//
// Creates the bouncers and starts the webcam

void setup() {
  size(640, 480);

  // Our old friend the for-loop used to go through the length of an
  // array adding new objects to it (Bouncers in this case)
  for (int i = 0; i < bouncers.length; i++) {
    // Each Bouncer just starts with random values 
    bouncers[i] = new Bouncer(random(0,width),random(0,height),random(-10,10),random(-10,10),random(20,50),color(random(255)));
  }
  
  // Start up the webcam
  video = new Capture(this, 640, 480, 30);
  video.start();
}

// draw()
//
// Processes the frame of video, draws the video to the screen, updates the Bouncers
// and then just draws an ellipse at the brightest pixel location. You code should
// do something much more interesting in order to actually interact with the Bouncers.

void draw() {
  // A function that processes the current frame of video
  handleVideoInput();

  // Draw the video frame to the screen
  image(video, 0, 0);
  
  // Our old friend the for-loop running through the length of an array to
  // update and display objects, in this case Bouncers.
  // If the brightness (or other video property) is going to interact with all the
  // Bouncers, it will need to happen in here.
  for (int i = 0; i < bouncers.length; i++) {
   bouncers[i].update();
   bouncers[i].display();
  }
  
  // For now we just draw a crappy ellipse at the brightest pixel
  fill(#ff0000);
  stroke(#ffff00);
  strokeWeight(10);
  ellipse(brightestPixel.x,brightestPixel.y,20,20);
}

// handleVideoInput
//
// Checks for available video, reads the frame, and then finds the brightest pixel
// in that frame and stores its location in brightestPixel.

void handleVideoInput() {
  // Check if there's a frame to look at
  if (!video.available()) {
    // If not, then just return, nothing to do
    return;
  }
  
  // If we're here, there IS a frame to look at so read it in
  video.read();

  // Start with a very low "record" for the brightest pixel
  // so that we'll definitely find something better
  float brightnessRecord = 0;

  // Go through every pixel in the grid of pixels made by this
  // frame of video
  for (int x = 0; x < video.width; x++) {
    for (int y = 0; y < video.height; y++) {
      // Calculate the location in the 1D pixels array
      int loc = x + y * width;
      // Get the color of the pixel we're looking at
      color pixelColor = video.pixels[loc];
      // Get the brightness of the pixel we're looking at
      float pixelBrightness = brightness(pixelColor);
      // Check if this pixel is the brighest we've seen so far
      if (pixelBrightness > brightnessRecord) {
        // If it is, change the record value
        brightnessRecord = pixelBrightness;
        // Remember where this pixel is in the the grid of pixels
        // (and therefore on the screen) by setting the PVector
        // brightestPixel's x and y properties.
        brightestPixel.x = x;
        brightestPixel.y = y;
      }
    }
  }
}
```

`Bouncer.pde`

```java
// Bouncer
//
// A class that defines a circle that can bounce around on the screen
// at a specific velocity.

class Bouncer {

  // Variables for position
  float x;
  float y;

  // Variables for velocity
  float vx;
  float vy;

  // The size of the Bouncer
  float size;

  // The current fill colour of the Bouncer
  color fillColor;

  // The default fill colour of the Bouncer
  color defaultColor;

  // Bouncer(tempX,tempY,tempVX,tempVY,tempSize,tempDefaultColor)
  //
  // Creates a Bouncer with the provided values by remembering them.

  Bouncer(float tempX, float tempY, float tempVX, float tempVY, float tempSize, color tempDefaultColor) {
    x = tempX;
    y = tempY;
    vx = tempVX;
    vy = tempVY;
    size = tempSize;
    defaultColor = tempDefaultColor;
    fillColor = defaultColor;
  }

  // update()
  //
  // Adds the Bouncer's current velocity to its position
  // and checks for bouncing off the walls.
  void update() {
    x += vx;
    y += vy;

    handleBounce();
  }

  // handleBounce()
  //
  // Checks if the bouncer is overlapping a side of the window
  // and if so reverses its velocity appropriately

  void handleBounce() {
    // Check the left and right
    if (x - size/2 < 0 || x + size/2 > width) {
      // Bounce on the x-axis
      vx = -vx;
    }

    // Check the top and bottom
    if (y - size/2 < 0 || y + size/2 > height) {
      // Bounce on the y-axis
      vy = -vy;
    }

    // Make sure the Bouncer isn't off the edge
    x = constrain(x, size/2, width-size/2);
    y = constrain(y, size/2, height-size/2);
  }

  // display()
  //
  // Draw an ellipse in the Bouncer's location, with its size
  // and with its fill
  void display() {
    noStroke();
    fill(fillColor);
    ellipse(x, y, size, size);
  }
}
```

## Grading

Grading for exercises will consider the following categories equally:

- Runs and meets the specifics of the brief given
- Has a suitable number of commits and commit messages (minimum five)
- Is well commented (both original and new code) (see [Final Project Pong code](https://github.com/pippinbarr/cart253-2017/tree/master/final_project/Pong) or the exercise code itself for examples of commenting).
- Has good naming conventions for variables and functions (for new code added)
- Is well structured, with new code added in sensible places in a sensible form

Each element is equally weighted in your the grade for the exercise and will be graded as follows:

- Non-submission / Unacceptable
- Adequate
- Excellent