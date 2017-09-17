# Exercise 01

## Logistics

__Grade:__ 2.5% of final grade.  
__Deadline:__ End of class on week of 25 September 2017.

### Submission

- You _must_ have your github repository link listed under your name on the [[People]] page so that we can see your work (otherwise you'll fail the exercise)
- You submit your exercises simply by _pushing_ them to github.com via GitHub Desktop so that they are visible online. 
- We will only consider changes timestamped _before_ the deadline.
- Your exercise must be in the [correct folder structure](https://github.com/pippinbarr/cart253-2017/wiki/CART253-File-Management) (e.g. this exercise should be in `exercises/exercise01/`)

## Exercise Focus

The focus this week is on understanding and using variables and conditionals for animation and interactivity.

## Exercise Steps

1. If you haven't already, set up a GitHub account and create your CART 253 repository.
2. Take the exercise code below and put it into a new Processing sketch called `exercise01` and place it in your `exercises` folder in your local repository.
3. __Commit__ this change with a message like "Started exercise 01"
4. Go through the code and make sure you understand how it works (run it too of course!), then __comment the code__ to prove that you understand what is happening.
5. __Commit__ this change with a message like "Commented exercise code".
6. __Add a new variable__ to the code and use it somewhere so that it changes and affects the visuals, e.g. you might want to add a `currentCircleSize` variable that changes over time, instead of the constant `CIRCLE_SIZE` that is used right now.
7. Put __comments__ around the changes you have made to the code that say something like "**CHANGED**" followed by an explanation.
8. __Commit__ this change with a message explaining what you did.
9. __Add a new conditional__ to the code that reacts to the user's input, e.g. you might want change the shape that is drawn based on where in the window the mouse is.
10. Put __comments__ around the changes you have made to the code that say something like "**CHANGED**" followed by an explanation.
11. __Commit__ this change with a message explaining what you did.
12. Don't forget to __push__ your repository to github.com either at the end or throughout
13. __You're done__!


## Exercise Code

```java
final int CIRCLE_SPEED = 7;
final color NO_CLICK_FILL_COLOR = color(250, 100, 100);
final color CLICK_FILL_COLOR = color(100, 100, 250);
final color BACKGROUND_COLOR = color(250, 150, 150);
final color STROKE_COLOR = color(250, 150, 150);
final int CIRCLE_SIZE = 50;

int circleX;
int circleY;
int circleVX;
int circleVY;

void setup() {
  size(640, 480);
  circleX = width/2;
  circleY = height/2;
  circleVX = CIRCLE_SPEED;
  circleVY = CIRCLE_SPEED;
  stroke(STROKE_COLOR);
  fill(NO_CLICK_FILL_COLOR);
  background(BACKGROUND_COLOR);
}

void draw() {
    if (dist(mouseX, mouseY, circleX, circleY) < CIRCLE_SIZE/2) {
    fill(CLICK_FILL_COLOR);
  }
  else {
    fill(NO_CLICK_FILL_COLOR);
  }
  ellipse(circleX, circleY, CIRCLE_SIZE, CIRCLE_SIZE);
  circleX += circleVX;
  circleY += circleVY;
  if (circleX + CIRCLE_SIZE/2 > width || circleX - CIRCLE_SIZE/2 < 0) {
    circleVX = -circleVX;
  }
  if (circleY + CIRCLE_SIZE/2 > height || circleY - CIRCLE_SIZE/2 < 0) {
    circleVY = -circleVY;
  }
}

void mousePressed() {
  background(BACKGROUND_COLOR);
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