* [Comparison with visuals (Jupyter nb)](https://github.com/nikhilkumarsingh/concurrent-programming-in-python/blob/master/asyncio-tut.ipynb)
* [Linus Torvaldes' view on processes vs threads](https://lkml.iu.edu/hypermail/linux/kernel/9608/0191.html)
* [Linux processes overview (with good diagrams)](https://devconnected.com/understanding-processes-on-linux/)

<br/>

## Definitions 
* **Process**: a program executing on your computer
    * A process is just a construct/abstraction an OS uses
    * A program is a passive entity, a process is an active entity
* **Thread**: a task associated with a process
    * A process usually has multiple threads
		
* A single-core CPU can run one process at a time
    * Each core inside a multi-core CPU can run one process/thread at a time
    * With **hyperthreading**, you can achieve 2 per core by making it appear to the OS that a single core is actually 2

* **Synchronous**

* **Asynchronous**

* **Concurrency** (single core): running and managing two or more tasks (process, program, thread) in overlapping time periods
    * Achieved through context switching on a single CPU
		
* **Parallelism** (multi-core): running multiple tasks simultaneously
    * Achieved with multiple CPUs or multiple cores on a single CPU

* **Locks**

* **Multiprocessing / multithreading**

* **Coroutines / Subroutines**

## Concurrency vs Asynchronous 
* **Concurrent**: Focuses on dividing tasks across multiple threads or processes
* **Asynchronous**: Focuses on non-blocking operations and cooperative multitasking within a single thread
* Use **Concurrent** Programming for **CPU-bound** tasks and **Asynchronous** Programming for **I/O-bound** tasks