# Move algorithm

This algorithm deserves its own wiki page as it is it's actions that creates concurrency situations.

We will try to describe its principle first and explain implementation details further on. We intentionally do not mention synchronisation here : different **synchronisation strategies will be added** to this base algorithm.

We could consider that the move of Persons are determined by an Algorithm and separate it in a separate module/object, but we won't for the sake of code simplicity.

## Principle

The move algorithm's principle is based on an azimuth point :
Each user is Person is able to move in the 8 directions on free Positions :
 - If there is no free position around the Person, the person stays where it is (it chooses the Position it already occupies).
ILLUSTRATION DONE
 - If there is at least one free position around the Person, the Person must choose the available position that is closest to the azimuth point.
The Person then moves to the chosen Position.
ILLUSTRATION DONE

This algorithm encourages moves (even if staying at the same position means staying closer to the azimuth Point, if there is a free position, the Person will always try to move).

<img src="https://yuml.me/diagram/activity/(start)->[person.current_position]->(list_possible_moves)->[possible_moves]->(choose_best_move)->[best_destination]->(person.move_to(destination))->(start)" >

## Implementation details