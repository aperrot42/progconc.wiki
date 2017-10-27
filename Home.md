# Concurrent Programming project

Original subject 

## [[Modeling]]

TODO : 
link to page.

## Move algorithm

TODO : 
link to page.

# Implementation

We've decided to select a languages that focuses on concurrency & safety while keeping a small runtime : Rust.

## Rust

Rust is a low level language that brings some object oriented features (traits, generics), some functional (pattern matching), some alien (lifetimes). It has no garbage collector but memory is implicitly managed.

Rust has a reputation of having a steep learning curve. This is true. It is mainly due to several unusual properties that are statically checked and which are supposed to make programs safe :
 - borrowing and variables owning,
 - lifetimes. 

These feature replace usual manual memory management and should prevent dangling pointers & memory leaking.