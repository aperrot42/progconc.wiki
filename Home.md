# Concurrent Programming project

Original subject 

## Modeling

The Subject references : *Person*s which are in a certain *Position* on a *Terrain*

We will first focus on creating these model objects.

A position :
 * is characterized by its coordinates : x and y.

A person :
 * has a position
 * can move to another position
 * given a list of positions, can decide which position it is best to move to

A Terrain :
 * is an array which coordinates are position coordinates (1 coordinate pair -> one position).
 * in a certain coordinate pair, there is : an obstacle, a person, or nothing.
 * x increases on the length of the Terrain
 * y increases on the height of the Terrain (direct math axis orientation)
 * can set a certain position to contain : a person, an obstacle or nothing
 * can check a list of positions around a certain position to see if they are empty.


## Move algorithm

The move algorithm is implemented using an azimuth point :
Each user is Person is able to move in the 8 directions on free Positions :
 - If there is no free position around the Person, the person stays where it is (it chooses the Position it already occupies).
 - If there is at least one free position around the Person, the Person must choose the position that reduces most the distance to the azimuth point.
The Person then moves to the chosen Position.

ILLUSTRATIONS TO DO