---
title: "Mini-project: Turtle Clicker"
description: Build a small clicker game by assembling code, completing key lines, and testing the result.
order: 13
draft: false
---

## Project brief

Build a simple game: click the turtle to increase your score and change its
colour. You will copy the setup code, write three important lines yourself,
then test and improve your game.

You will practise variables, lists, functions, events, and testing. This is a
mini-project, so it does not need to include every feature from the quiz
project.

## Before you start

Use a desktop Python editor that can open Turtle graphics, such as Thonny or
IDLE. Create a new file called `turtle_clicker.py`. Copy each section into
the **same file**, in order. Save after each section, but wait until Section
4 to run the program: the window needs the final event-loop line to stay open.

## Section 1: Set up the game

Copy this code to the top of your file. It imports Turtle and random choice,
creates a score, and opens the game window.

```python
import turtle
import random

score = 0
colours = ["red", "blue", "green", "purple", "orange", "gold"]

screen = turtle.Screen()
screen.title("Turtle Clicker")
screen.bgcolor("black")
```

This prepares the game window. It will not stay open on its own yet; that is
expected at this stage.

## Section 2: Add the click target and scoreboard

Add this code below Section 1. It creates one Turtle to click and another to
write the score.

```python
button = turtle.Turtle()
button.shape("turtle")
button.shapesize(5)
button.color("lime")

pen = turtle.Turtle()
pen.hideturtle()
pen.penup()
pen.color("white")
pen.goto(0, 130)
pen.write("Clicks: 0", align="center", font=("Arial", 24, "bold"))
```

This code creates a large green turtle and the starting score. You will see
them when you run the completed program in Section 4.

## Section 3: Write what happens when clicked

Add this function below Section 2. Complete the three TODOs yourself. Keep
the indentation inside the function.

```python
def clicked(x, y):
    global score
    # TODO 1: increase score by one
    # TODO 2: change the button to a random colour from colours
    pen.clear()
    # TODO 3: write the updated score
```

Hints:

- To increase a number, use the pattern `score = score + 1`.
- `random.choice(colours)` picks one item from the `colours` list.
- Use `pen.write()` and an f-string so the displayed number comes from
  `score`. The original score line in Section 2 is a useful pattern.

Replace each TODO comment with your code. Keep `pen.clear()` before the new
score is written, or the old and new scores will overlap.

`global score` lets this function update the `score` variable created near
the top of the file. Turtle supplies the `x` and `y` click coordinates to
the function; this game does not need to use them.

## Section 4: Connect the click and run the game

Add these two lines at the bottom of your file, with no indentation:

```python
button.onclick(clicked)
turtle.done()
```

`button.onclick(clicked)` tells Turtle which function to run when the button
is clicked. `turtle.done()` keeps the graphics window listening for clicks.

## Checkpoint: test your game

| Test | Action | Expected result |
| --- | --- | --- |
| Starting score | Run the program | The window shows `Clicks: 0` |
| First click | Click the turtle once | The score becomes `Clicks: 1` |
| Repeated clicks | Click it several more times | The score increases by one each time |
| Colour change | Click several times | The turtle changes to colours from your list |

If the score does not change, check that `button.onclick(clicked)` is at the
bottom and that the function name is spelled exactly the same in both
places.

## Improve your game

Choose at least one improvement:

- Change the background, turtle shape, size, or colours.
- Add a message when the player reaches a target score.
- Keep a best score and display it.
- Make the turtle move to a new position after each click.

Before adding an improvement, write what you expect to happen. Try it, then
record whether the result matched your prediction.

## If something goes wrong

- **`NameError` for `score`, `button`, or `pen`:** check that earlier
  sections are above the function that uses them.
- **`IndentationError`:** check that the lines inside `clicked` are indented
  by the same amount.
- **The score is erased but does not reappear:** check that your TODO 3
  writes the score after `pen.clear()`.
- **The window closes immediately:** check that `turtle.done()` is at the
  end of the file.
- **Nothing happens on a click:** check the function name in
  `button.onclick(clicked)`.

## Exit check

Explain what `button.onclick(clicked)` does. Why does the click function
include `global score`?

## Answers

`button.onclick(clicked)` connects a click on the Turtle to the `clicked`
function. Turtle passes the click's x- and y-coordinates to that function.
`global score` allows the function to update the `score` variable created
outside the function.

### Complete reference version

Try to complete Sections 1-4 before using this version. Compare it with your
program and make sure you can explain what each part does.

```python
import turtle
import random

score = 0
colours = ["red", "blue", "green", "purple", "orange", "gold"]

screen = turtle.Screen()
screen.title("Turtle Clicker")
screen.bgcolor("black")

button = turtle.Turtle()
button.shape("turtle")
button.shapesize(5)
button.color("lime")

pen = turtle.Turtle()
pen.hideturtle()
pen.penup()
pen.color("white")
pen.goto(0, 130)
pen.write("Clicks: 0", align="center", font=("Arial", 24, "bold"))

def clicked(x, y):
    global score
    score = score + 1
    button.color(random.choice(colours))
    pen.clear()
    pen.write(f"Clicks: {score}", align="center", font=("Arial", 24, "bold"))

button.onclick(clicked)
turtle.done()
```

## Success criteria

- I assembled the code sections in the right order.
- I wrote the score update, random colour change, and updated score display.
- I tested the starting score and at least three clicks.
- I can explain how the click is connected to the function.
- I made or planned one improvement.
