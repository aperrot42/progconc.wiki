# Concurrent Programming project

Original subject 

## Modeling

The Subject references : *Person*s which are in a certain *Position* on a *Terrain*.

We will first focus on creating these model objects.

[Point](https://github.com/antonin07130/progconc/blob/master/src/domain/mod.rs) or Position :
 * is characterized by its coordinates : x and y.

[Person](https://github.com/antonin07130/progconc/blob/master/src/domain/person.rs)
 * has a position
 * can move to another position
 * given a list of positions, can decide which position it is best to move to

A [Terrain](https://github.com/antonin07130/progconc/blob/master/src/domain/terrain.rs) :
 * is a 2D array which indexes are position coordinates (1 index pair -> one position).
 * in a certain coordinate pair, there is : an obstacle, a person, or nothing.
 * x increases on the length of the Terrain
 * y increases on the height of the Terrain (direct math axis orientation)
 * can set a certain position to contain : a person, an obstacle or nothing
 * can check a list of positions around a certain position to see if they are empty.


## Move algorithm

We could consider that the move of Persons are determined by an Algorithm and separate it in a separate module/object, but we won't for the sake of code simplicity.


The move algorithm's principle is based on an azimuth point :
Each user is Person is able to move in the 8 directions on free Positions :
 - If there is no free position around the Person, the person stays where it is (it chooses the Position it already occupies).
ILLUSTRATION DONE
 - If there is at least one free position around the Person, the Person must choose the available position that is closest to the azimuth point.
The Person then moves to the chosen Position.
ILLUSTRATION DONE

This algorithm encourages moves (even if staying at the same position means staying closer to the azimuth Point, if there is a free position, the Person will always try to move).

## 


## Concurrency issues

Before starting to code, based only on the description of the problem and provided directions for scenario 1 we see that :

 - potential changes in the environment between the beginning of the move algorithm and the end (without any synchronisation a free spot can be occupied by the time the thread is done with the move selection) may lead to suboptimal choices.
ILLUSTRATION DONE
 - another related issue (changes between reading the environment, deciding to move and actually moving) : potentially several threads (Persons) will want to reach a common position (concurrent mutation of the same position).
ILLUSTRATION DONE

### Solution proposal

I can see 3 different solutions to the concurrency issue from the previous section, we can :
 - Solution A : Have a critical section on move calculation and move execution for one Person. (This is equivalent to blocking for reading and writing the whole Terrain for every Person but the Person currently moving).
This way, a person is sure that the free places it read on the terrain are still free when it is done with move computation, and that it can safely move to these positions.


ILLUSTRATION TO DO

 - Solution A': Do not implement any synchronisation algorithm on move selection (reading Terrain positions and selecting one Position for the next move). Implement a critical section on move execution (writes to Terrain, and have them fail if the selected position is occupied : it is bad luck, sometimes, position selection result collides between Persons, when it happens, just run another computation hoping for it not to collide with someone else's).


 - Solution B : Block the surroundings of a person (A) while it calculates and does it's next move. Any other person (B) immediately nearby willing to move in the same area will have to wait for A to release read & write access to the area before blocking an overlapping area and start estimating it's next move.


# Implementation

We've decided to select a languages that focuses on concurrency & safety while keeping a small runtime : Rust.

## Rust

Rust is a low level language that brings some object oriented features (traits, generics), some functional (pattern matching), some alien (lifetimes). It has no garbage collector but memory is implicitly managed.

Rust has a reputation of having a steep learning curve. This is true. It is mainly due to several unusual properties that are statically checked and which are supposed to make programs safe :
 - borrowing and variables owning,
 - lifetimes. 

These feature replace usual manual memory management and should prevent dangling pointers & memory leaking.