# Concurrent Programming project

http://www.i3s.unice.fr/~riveill/programmation-concurrente/projet.pdf

## [[Modeling]]

This chapter explains how we went from the description of the problem to some code artifacts (objects and functions). The functions that result from this analysis are contained within a `model` module.

## [[Move algorithm]]

This chapter explains the move algorithm, focusing on it's logic wihtout taking care of multithreading. This has an important impact on the rest of the project.

# Implementation

We've decided to select a languages that focuses on concurrency & safety while keeping a small runtime : Rust.

## [[Language details]]

This chapter is about the Rust language : why choosing this language, what are its multi-threading capabilities.

## [[Concurrency]] and solutions proposals

This chapter explains the algorithms used in this project to answer directives, it also analyses the potential concurrency problems we may face.

## [[Simulation]] and results

This is a sort analysis of the results we got by compiling the program and by running a sequential and parallel version of our algorithm, comparing performances.