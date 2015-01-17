# gameLogic

## Introduction
gameLogic package contains the back-end code of our project. Our game entities are defined in the gameLogic package, e.g. Goal, Player, Resource, Train, Station.


## gameLogic.goal
This package is responsible for defining and managing goals, defining the Goal, GoalManager and GoalListener.

### Goal
Defines the Goal entity, its members contain origin and destination stations, turn when it was issued, whether the goal has been completed yet and an optional constraint of the name of the train which can complete the goal, if null, any train can complete this goal.

All goals have a completed boolean flag within them to allow historic goals to be stored.  This is used to define a winner to the game based on the amount of goals successfully completed.  Whilst this could constitute a form of scoring, which is not included within this assessment, it is necessary to bring the game to a conclusion and this provides a very simple way to do that.  The complexity of the individual goal is not taken into account, nor is how the player completes it so leaves plenty of room for development of a scoring system in the future whilst still presenting a working playable game. 
#### Constructor
Constructor needs the origin and destination stations and the turn when it was issued.
#### addConstraint
First argument tells which type of constraint it is (currently only train constraint supported), second argument specifies the value of the constraint.
#### isComplete
When given a train it can tell whether the train has completed the goal.
#### toString
Creates a nice description of the goal

### GoalManager
To increase the range of available goals, GoalManager uses a list of all stations and train types to generate a different goal each time.  That goal can then be allocated to a player and later checked when a train arrives at it’s destination to see if that goal has been met.

## gameLogic.map

## gameLogic.resource

## gameLogic.test

## gameLogic.util

