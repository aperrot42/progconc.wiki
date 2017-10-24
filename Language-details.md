# Rust




# Rust threads

Rust threads are directly system threads : there is a one to one mapping between a Rust Thread and a system Thread. There is no Rust threads grouping into one system thread (Green Threads) as in some other languages (Java, Go).

The syntax is quite straightforward, Rust uses anonymous functions to define Thread's behaviour.

Some code examples :

 * Spawning a new Thread :
```rust
let a: Object = Object::New();
let thread_handle : JoinHandle<_> = thread::spawn(move || {
  println!(Hi from thread);
  a.do_something();
});
```

 * Capturing local variables :  
You may notice the use of the *move* keyword as a prefix of the anonymous function : this way, the anonymous function takes ownership of the variables used inside it : `a` will be captured by the thread, and destroyed when the thread ends.
```rust
let a: Object = Object::New();

let thread_handle = thread::spawn(move || {
  a.do_something();
});
```

 * Wait for a thread to end :  
```rust
thread_handle.join();
```

# Rust Synchronisation mechanisms

Rust provides basic synchronisation mechanisms. They are combined with the ownership system to prevent data races. Deadlocks can be created.


## Channels

Rust provides channels for synchronization. Their usage is quite straightforward. They can transmit variables together with their ownership.






Sources :
Rust documentation
Wikipedia (definitions).