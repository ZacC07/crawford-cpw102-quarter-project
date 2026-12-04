# Engineering Design Document


## Overview

[Provide a system-level explanation of:

- major components of your application and how they interact.
- data flow at a high level

A friend should be able to read this section and, at a glance, understand how the application works. ]

the application creates a grid using *tkinter*, then allows the user to input some function for x and y based on t (a parametric equation). Then, it takes your equation, and modifies it so the computer can read the instructions given by the user. The main components are `main.py` (how the computer draws the grid and on the grid) that takes inputs from the compiler, which takes an input from the parser, which takes an input from the user.

## System Diagrams

[This document must include one or more of the following:

- block diagram of your proposed functions and modules, including external libraries
- flowchart of logic for critical flows
- mockups of any program-driven user interfaces, if applicable]

![Flow Image](Flow_Image.png)

## Technical Details


### Inputs

[What information will you take from the user? How will you take it (terminal, UI, file, ext)? What data types will you need to store user-entered information? ]
we will take strings from the user through the terminal. We will also take 3 floats and store them as such for `t`

#### Handling bad inputs

[How will your app handle bad user inputs?]

there will be fail-safes to try to prevent bad inputs from reaching too far into the code. This would mean using exception handling, raising errors that try to explain in a user friendly way what went wrong.

### Logic

[At a high level, describe the logic you will need to apply. What Python tools will you use to capture that logic? For loops, while loops, exceptions?]

I will need to use a lot of recursion, considering I might need to parse something complicated like

```math
\cos((2\arcsin(1)+3\pi)/(2*5))/\cos((2\arcsin(1\cos(5t))+3pi)/(2*5))\sin(t)
```
so I expect recursion will work much better than loops would.


### Functions

[How will you break your flow of logic up into functions? Write some psuedo code for your `main()` function to show how your app will coordinate its duties.]

``` python
def main():
    create_grid()

    input_x_equation = input("x equation: ")
    input_y_equation = input("y equation: ")

    t_start = float(input("t start: "))
    t_end = float(input("t end: "))
    t_step = float(input("t step: "))

    Fx = compile(input_x_equation)
    Fy = compile(input_y_equation)

    plot_function()

main()
```

### Libraries

[How can you leverage external libraries to:

- take advantage of functionality already written and tested by others?
- improve the performance, user experience, or features in your application?

All apps should leverage libraries. ]

I'll mainly be using tkinter as it will allow me to create a canvas to draw on, but built in libraries like math, operator, and re will be required for math/operator handling and regex for easier parsing.

### Output

[What exactly will you output to the user? Options could be:

- printing a report to the terminal at the end of a program
- repeatedly giving users updates on an iterative process
- creating a file based on user-entered data

If applicable, show an example output below:]

The output will be a tkinter window with your function plotted.