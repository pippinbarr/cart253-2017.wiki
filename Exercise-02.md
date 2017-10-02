# Exercise 02

## Logistics

__Grade:__ 2.5% of final grade.  
__Deadline:__ End of class on week of 2 October 2017.

### Submission

- You _must_ have your github repository link listed under your name on the [[People]] page so that we can see your work (otherwise you'll fail the exercise)
- You submit your exercises simply by _pushing_ them to github.com via GitHub Desktop so that they are visible online. 
- We will only consider changes timestamped _before_ the deadline.
- Your exercise must be in the [correct folder structure](https://github.com/pippinbarr/cart253-2017/wiki/CART253-File-Management) (e.g. this exercise should be in `exercises/exercise02/`)

## Exercise Focus

The focus this week is on understanding and using functions for organising code and continuing our work with 'physics', and with a loop thrown in for good measure.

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

```java
color backgroundColor = color(0);

int numStatic = 1000;
int staticSizeMin = 1;
int staticSizeMax = 3;
color staticColor = color(200);

int paddleX;
int paddleY;
int paddleVX;
int paddleSpeed = 10;
int paddleWidth = 128;
int paddleHeight = 16;
color paddleColor = color(255);

int ballX;
int ballY;
int ballVX;
int ballVY;
int ballSpeed = 5;
int ballSize = 16;
color ballColor = color(255);

void setup() {
  size(640, 480);
  
  setupPaddle();
  setupBall();
}

void setupPaddle() {
  paddleX = width/2;
  paddleY = height - paddleHeight;
  paddleVX = 0;
}

void setupBall() {
  ballX = width/2;
  ballY = height/2;
  ballVX = ballSpeed;
  ballVY = ballSpeed;
}

void draw() {
  background(backgroundColor);

  drawStatic();

  updatePaddle();
  updateBall();

  drawPaddle();
  drawBall();
}

void drawStatic() {
  for (int i = 0; i < numStatic; i++) {
   float x = random(0,width);
   float y = random(0,height);
   float staticSize = random(staticSizeMin,staticSizeMax);
   fill(staticColor);
   rect(x,y,staticSize,staticSize);
  }
}

void updatePaddle() {
  paddleX += paddleVX;  
  paddleX = constrain(paddleX,0+paddleWidth/2,width-paddleWidth/2);
}

void updateBall() {
  ballX += ballVX;
  ballY += ballVY;
  
  handleBallHitPaddle();
  handleBallHitWall();
  handleBallOffBottom();
}

void drawPaddle() {
  rectMode(CENTER);
  noStroke();
  fill(paddleColor);
  rect(paddleX, paddleY, paddleWidth, paddleHeight);
}

void drawBall() {
  rectMode(CENTER);
  noStroke();
  fill(ballColor);
  rect(ballX, ballY, ballSize, ballSize);
}

void handleBallHitPaddle() {
  if (ballOverlapsPaddle()) {
    ballY = paddleY - paddleHeight/2 - ballSize/2;
    ballVY = -ballVY;
  }
}

boolean ballOverlapsPaddle() {
  if (ballX - ballSize/2 > paddleX - paddleWidth/2 && ballX + ballSize/2 < paddleX + paddleWidth/2) {
    if (ballY > paddleY - paddleHeight/2) {
      return true;
    }
  }
  return false;
}

void handleBallOffBottom() {
  if (ballOffBottom()) {
    ballX = width/2;
    ballY = height/2;
  }
}

boolean ballOffBottom() {
  return (ballY - ballSize/2 > height);
}

void handleBallHitWall() {
  if (ballX - ballSize/2 < 0) {
    ballX = 0 + ballSize/2;
    ballVX = -ballVX;
  } else if (ballX + ballSize/2 > width) {
    ballX = width - ballSize/2;
    ballVX = -ballVX;
  }
  
  if (ballY - ballSize/2 < 0) {
    ballY = 0 + ballSize/2;
    ballVY = -ballVY;
  }
}

void keyPressed() {
  if (keyCode == LEFT) {
    paddleVX = -paddleSpeed;
  } else if (keyCode == RIGHT) {
    paddleVX = paddleSpeed;
  }
}

void keyReleased() {
  if (keyCode == LEFT && paddleVX < 0) {
    paddleVX = 0;
  } else if (keyCode == RIGHT && paddleVX > 0) {
    paddleVX = 0;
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

- Unacceptable (not submitted, not present, or just not good enough)
- Good effort (not correct or not complete, but in the right direction)
- Correct (correct or better than correct)