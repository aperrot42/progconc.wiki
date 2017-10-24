# Rust




# Rust threads

Rust threads are directly system threads : there is a one to one mapping between a Rust Thread and a system Thread. Unlike Go or Java, there is natively no Green Thread.

The syntax is quite straightforward, Rust uses anonymous functions to define Thread's behaviour. Threads may retain ownership of the variables captured by the anonymous function.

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
You may notice the use of the *move* keyword as a prefix of the anonymous function : this way, the anonymous function takes ownership of the variables used in its scope : `a` will be _captured_ by the thread, and destroyed when the thread ends.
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

Rust provides multiple producer, single receiver channels for synchronization. Their usage is quite straightforward. They can transmit variables together with their ownership.

A common use case is to provide the a thread with the emitting end of the channel while seeing the receiving end on the main thread. The main thread can then sequentially read transmitted variables.


 * Declare a new channel :
This is usually done in the main thread. At least prior to spawning a thread. 
```rust
let (tx, rx) = mpsc::channel();
```

 * Move transmitter to different threads :
This is a perfect use case for the key word move : as tx is used by the first thread, it is moved into the first thread
```rust
let (tx, rx) = mpsc::channel();

let tx1 = tx.clone();
let thread_handle = thread::spawn(move || {
    let a: Object = Object::New();
    a.do_something();
    tx.send(a); // a's ownership is gone
    
    //a can't be used in this thread anymore.
    
});

let thread_handle2 = thread::spawn(move || {
    let b: Object = Object::New();
    b.do_something();
    tx.send(b); // b's ownership is gone,

    //b can't be used in this thread anymore.
    
});
```

 * Receive variables on the other end of the channel :
It is possible to block until something arrives through the channel, or to iterate over received items. When all transmitter are destroyed, the iterator over `rx`'s results ends.
```rust
for received in rx {
        println!("Got something from a thread !");
        received.doSomething();
    };
```

## Mutex





Sources :
Rust documentation
Wikipedia (definitions).