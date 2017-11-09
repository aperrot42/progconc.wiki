# Performance analysis

## Parallel implementation v0 (t0) : One person per thread

### Execution time, and time spent on system calls vs on user code.

![graph image ](https://github.com/antonin07130/progconc/blob/master/wiki/measures/chart_time_t0.png)
[Link to graph](https://docs.google.com/spreadsheets/d/e/2PACX-1vRrsgKTqm2TVHPkb1B9LT4PYajyUMFQAq8DdBEjp0GO9eMfxrdL7cZ95N1kbyyIM1Yrf-NAjfI6YnAU/pubchart?oid=1768334128&format=interactive)

We note that :
 - The program spends a lot of system time. This is certainly due to many context switch between threads : operations carried out in all those threads are very short (move algorithm is simple), it makes this algorithm very inefficient.
 - We can see the multithreading effect : the sum of system and user time is higher than the overall execution time because my computer has several cores and execute some computation in parallel.

### Memory consumption.

![graph image](https://github.com/antonin07130/progconc/blob/master/wiki/measures/chart_mem_t0.png)
[Link to graph](https://docs.google.com/spreadsheets/d/e/2PACX-1vRrsgKTqm2TVHPkb1B9LT4PYajyUMFQAq8DdBEjp0GO9eMfxrdL7cZ95N1kbyyIM1Yrf-NAjfI6YnAU/pubchart?oid=1839188762&format=interactive)

We note that memory consumption follows the amount of Persons in the terrain : more persons => more threads => more memory.


## Sequential implementation (t2)

### Execution time, and time spent on system calls vs on user code :

![Graph exec time t2](https://github.com/antonin07130/progconc/blob/master/wiki/measures/chart_time_t2.png)
[Link to graph](https://docs.google.com/spreadsheets/d/e/2PACX-1vRrsgKTqm2TVHPkb1B9LT4PYajyUMFQAq8DdBEjp0GO9eMfxrdL7cZ95N1kbyyIM1Yrf-NAjfI6YnAU/pubchart?oid=1673505865&format=interactive)

We note that :
 - Execution time is very short, and almost no time is waisted on system calls.
 - Execution time is equal to system time and user time, which make sense : this is not a parallel algorithm.

### Memory consumption

![Graph mem t2](https://github.com/antonin07130/progconc/blob/master/wiki/measures/chart_mem_t2.png)
[Link to graph](https://docs.google.com/spreadsheets/d/e/2PACX-1vRrsgKTqm2TVHPkb1B9LT4PYajyUMFQAq8DdBEjp0GO9eMfxrdL7cZ95N1kbyyIM1Yrf-NAjfI6YnAU/pubchart?oid=407037163&format=interactive)

Memory consumption is not continuously increasing depending on the number of Persons. But it's variance is not very important : We can see that in this scenario, Terrain takes a lot of memory and Persons are very lightweight objects that do not occupy too much memory (even if there is a lot of Persons).

This is also reassuring concerning memory leaks : If memory was increasing a lot when we generate a lot of moves it could also have meant that moves are leaking memory somewhere.

## Conclusion

We see that our parallel algorithm does not perform well compared to the mono-threaded version. It uses quite a lot of memory(*6 compared to the mono threaded version) and spends quite a lot of time in system calls (meaning that there are a lot of context swaps).

Also as one movement from one person blocks the whole Terrain, the gain in terms of performance is not important : the blue curve would be much more under the sum of system and user time if the parallelism was strong.
