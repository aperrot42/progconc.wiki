# Rust

Rust is a low level language that focuses on memory safety. It has a surprising compiler, implementing principle form Research languages, making programming Rust different from programming other usual (C, C++, Java, C#) imperative languages.

## Language features and selection

Some interesting features for this project (from [Rust website](https://www.rust-lang.org/en-US/) ) :
  - [[threads without data races]]
  - guaranteed memory safety
  - efficient C bindings (for Posix measurements)

Some interesting features for me :
  - learn new techniques (ownership programming).
  - really ? compile time detection of data races and thread safety issues ? I have to check it for myself !
  - really ? a fast low level language that prevents invalid references and memory leaks at compile time ? I have to check it for myself !

Moreover, learning a new language is always enriching !

## [Rust Threads](https://doc.rust-lang.org/book/second-edition/ch16-01-threads.html)

### Description

Rust threads are directly system threads : there is a one to one mapping between a Rust Thread and a system Thread. Unlike Go or Java, there is natively no Green Thread.

The syntax is quite straightforward, Rust uses anonymous functions to define Thread's behaviour.


Threads may retain ownership of the variables captured by the anonymous function. This is good to prevent unwanted data races. But it may be limiting for some use cases. In order to provide reference to a shared object, Rust forces us to use **read only** reference counted pointers ( [Arc](https://doc.rust-lang.org/std/sync/struct.Arc.html) ).


### Code samples

 * Spawning a new Thread :
```rust
let a: Object = Object::New();
let thread_handle : JoinHandle<_> = thread::spawn(move || {
  println!(Hi from thread);
  a.do_something();
});
```

 * Wait for a thread to end :  
```rust
thread_handle.join();
```

 * Capturing (moving) local variables :  
You may notice the use of the **move keyword** as a prefix of the anonymous function : this way, the anonymous function takes ownership of the variables used in its scope : `a` will be _captured_ by the thread, and destroyed when the thread ends.
```rust
let a: Object = Object::New();

let thread_handle = thread::spawn(move || {
  a.do_something();
});
```

 * Sharing an object :  
In this situation, we are sharing a reference to a in 2 different threads. The call to `clone()` increases the reference count of the pointer. When a reference goes out of scope, the reference count decreases but the object is still available until the reference count reaches 0 : at this point the object is destroyed.
```rust
let a: Arc<Object> = Arc::New(Object::New());

a2 = a.clone(); // increase reference count
let thread_handle1 = thread::spawn(move || { // thread 1
  a.read(); // a belongs to thread 1
});

let thread_handle2 = thread::spawn(move || { // thread 2
  a2.read(); // a2 belongs to thread 2
});
```


# Rust Synchronisation mechanisms

Rust provides basic synchronisation mechanisms. They are combined with the ownership system to prevent data races. Deadlocks can be created.

In this section I use _object_ and _variable_ terms interchangeably to describe transmitted items.


## [Mutex](https://doc.rust-lang.org/std/sync/struct.Mutex.html)

### Description

Mutex are part of the language's standard library. They are used in this project to implement critical sections.
Mutex completely block a variable and can be unlocked only by one thread at a time. Other thread requesting to unlock the object must wait until it is released.

Usually, we will want a mutex to be shared by several thread. Thus we usually encapsulate mutex in a reference counted pointer.

The only available primitive is `lock()`, unlocking is implicitly managed by the lifetime of the result of the `lock()` operation.



### Code samples


 * Declare a new mutex and protect a variable :

_Note the Arc::new() which is the reference counting pointer._

```rust
let protected_terrain = Arc::new(Mutex::new(terrain_obj));
```

 * Let a thread reference the mutex (and use it) :
Notes :
 - The usage of clone() to increase the reference count of the Arc that references the mutex.
 - 
```rust
// first we create a new reference to the terrain (increasing the Arc reference count)
let pterrain = protected_terrain.clone();

let thread_handle : JoinHandle<_> = thread::spawn(move || {
    // do uncritical stuff

    { // beginning of critical section (we declare a scope to contain the mutex.lock()'s return lifetime)
    let mut exclusive_terrain = pterrain.lock().unwrap();
    
    exclusive_terrain.mutate_and_or_do_critical_stuff();
    
    } // exclusive_terrain goes out of scope : end of critical section

    // do uncritical stuff
});
```





## [Barrier](https://doc.rust-lang.org/std/sync/struct.Barrier.html)


### Description

Rust Barrier are based on a synchronised counter. It is initialised to block `N` threads It blocks threads. It blocks threads calling its `wait()` function until it has counted that N thread called `wait()`, at which point the Barrier "opens up" unlocking all N Threads.

### Code samples



 * Declare a new Barrier :  

_Note : the constructor takes the number of threads to synchronize._

```rust
use std::sync::Barrier;

let barrier = Barrier::new(10);
```

 * Use a Barrier :
```rust
for _ in 0..10 {
    let c = barrier.clone();
    handles.push(thread::spawn(move|| {
        println!("before wait");
        c.wait(); // <- that is the rendez vous of all thread : when they all rech this point the Barrier is released
        println!("after wait");
    }));
```

## [Channel](https://doc.rust-lang.org/std/sync/mpsc/fn.channel.html)s

### Description

Rust provides multiple producer, single receiver channels for synchronization. Their usage is quite straightforward. They can transmit variables together with their ownership.

A common use case is to provide the a thread with the emitting end of the channel while seeing the receiving end on the main thread. The main thread can then sequentially read transmitted variables.

We only use it in this project for debugging and safety monitoring.

### Code samples

 * Declare a new channel :
This is usually done in the main thread, prior to spawning a thread. 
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