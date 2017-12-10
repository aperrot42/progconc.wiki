# Threads with no datarace : did Rust really solve the problem.

[Going deeper in rust documentation](https://doc.rust-lang.org/beta/nomicon/races.html#data-races-and-race-conditions) shows that this argument is valid on a restrictive definition of data-race.

## Which type of race condition does Rust prevent :

Data race, for Rust is defined as such :
1. two or more threads concurrently accessing a location of memory
1. one of them is a write
1. one of them is unsynchronized

Safe Rust coding prevents these situations from arising : the ownership system only transmit ownership of objects to different threads : there are never 2 threads owning the same variable with write access.

**BUT** it does not prevent Deadlocks related to concurrent access to shared resources or bad synchronisation, it just prevents _undefined behaviour_ linked to memory corruption.

As the Advanced programming guide on Rust states : 
```
However Rust does not prevent general race conditions.`
[...]
Still, a race condition can't violate memory safety in a Rust program on its own
```

## Conclusion

Safe Rust Does prevent DATA race meaning that variables will never be concurrently written (because only one thread owns one variable at a certain point in time). But Race conditions can still arise from your synchronisation logic. They cannot lead to memory corruption, but can lead to incorrect or deadlock situations at best.