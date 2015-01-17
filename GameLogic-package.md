# gameLogic

## Introduction
gameLogic package contains the back-end code of our project. Our game entities are defined in the gameLogic package, e.g. Goal, Player, Resource, Train, Station.

## gameLogic.goal
This package is responsible for goals, defining the Goal, GoalManager and GoalListener.
### Goal
Defines the Goal entity, its members contain origin and destination stations, turn when it was issued, whether the goal has been completed yet and an optional constraint of the name of the train which can complete the goal, if null, any train can complete this goal.
#### Constructor
Constructor needs the origin and destination stations and the turn when it was issued.
#### addConstraint
First argument tells which type of constraint it is (currently only train constraint supported), second argument specifies the value of the constraint.
#### isComplete
When given a train it can tell whether the train has completed the goal.
#### toString
Creates a nice description of the goal

### GoalManager


## gameLogic.map

## gameLogic.resource

## gameLogic.test

## gameLogic.util

