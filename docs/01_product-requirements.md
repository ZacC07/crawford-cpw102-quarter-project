# Product Requirements Document


## Problem

It's difficult to graph an equation using code since you'd have to edit the code itself. This is to help a theoretical every day user who doesn't want to learn how to code but knows how to write a math equation.

## Desired outcome

it should take 2 inputs (x and y) based on the variable t and output a graph to show the equation

## Scope

this will cover any user attempting to graph a parametric function with most functions and operations

## Out of Scope

I plan on updating the app as I go, but I don't think I want to deal with extra variables, as I'm not sure how I'd implement them. Also I'll leave out complicated concepts like integrals cause I really don't want to use scipy. Also functions with more than 2 inputs like tan2(`a`,`b`) are not functions I'll be trying to implement.


## Requirements

numpy
re (builtin)
dataclasses (builtin)
typing (builtin)
operator (builtin)
math (builtin)

### The product must

- take 2 inputs x and y
- convert those inputs to functions
- display the output as a graph

### The product should

- use error handling to help users if they make a mistake in their input

### The product could

- be able to take in tokens instead of a string?
