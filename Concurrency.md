# Concurrency

Let's go back to the first goal of this project : experiment concurrency issues and find methods to resolve them.

I decided to first implement a sequential version of the project, and then modify it to add concurrency management features.

## Scenario 1

This first version of the project directs us toward implementing concurrency with one Thread per Person.

### Issues to resolve

Before starting to code, based only on the description of the problem and provided directions for scenario 1 we see that :

 - potential changes in the environment between the beginning of the move algorithm and the end (without any synchronisation a free spot can be occupied by the time the thread is done with the move selection) may lead to suboptimal choices.  

![suboptimal choices illustration](https://github.com/antonin07130/progconc/blob/master/wiki/suboptimal_choices_illustr.png)

 -  (changes in the environem)

 - The same situation (changes between reading the environment, deciding to move and actually moving) can lead to thread trying to move persons to the same position (concurrent mutation).  

![reach same pos illustration](https://github.com/antonin07130/progconc/blob/master/wiki/reach_same_pos_illustr.png)

### Solutions proposal

I can see 3 different solutions to the concurrency issue from the previous section.

#### Solution A : One critical section to rule them all.

This solution consists in having a critical section on move calculation **and** move execution for one Person.
This is equivalent to blocking for reading and writing the whole Terrain for every Person but the Person currently moving.
  
This way, a person is sure that the free places it read on the terrain are still free when it is done with move computation, and that it can safely move to one these positions.

ILLUSTRATION TO DO

#### Solution A' : Try and repeat (not implemented)
This solution is based on "let's hope other Persons do not at faster than I think" :
The idea is to implement no synchronisation on reading actions and only have a critical section on move actions. If a move action fails, then the Person has to retry an other computation/move later.
  
In other words : we let a Person read the terrain and use a potentially outdated information to select the best move. The synchronisation then happens on the move execution : there is only one user effectively moving at the time : at this point the Person will **TRY** to move, if the move is successful (no one took the spot meanwhile), good, otherwise, the Person goes for another round.


#### Solution B : Local block (not implemented)
Block the surroundings of a person (A) while it calculates and does it's next move. Any other person (B) immediately nearby willing to move in the same area will have to wait for A to release read & write access to the area before blocking an overlapping area and start estimating it's next move.
The important thing here is that it is only the surroundings of A which are blocked. Another person, far away can do its move simultaneously.
  
This solution is quite complex to implement with Rust as it is designed to prevent this type of manipulation. We could think of a `Terrain` made only of Mutex locks : it would mean an extremely high overhead.