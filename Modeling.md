
# Modeling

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
