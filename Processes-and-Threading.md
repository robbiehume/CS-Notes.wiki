* [Comparison with visuals (Jupyter nb)](https://github.com/nikhilkumarsingh/concurrent-programming-in-python/blob/master/asyncio-tut.ipynb)
* [Linus Torvaldes' view on processes vs threads](https://lkml.iu.edu/hypermail/linux/kernel/9608/0191.html)
* [Linux processes overview (with good diagrams)](https://devconnected.com/understanding-processes-on-linux/)

<br/>

| **Concept**          | **Definition**                                                         | **Typical Use Case**                             | **Efficiency**            |
|----------------------|------------------------------------------------------------------------|-------------------------------------------------|---------------------------|
| **Process**           | Independent execution unit with its own memory                        | Running separate applications                   | High overhead, isolated   |
| **Thread**            | Lightweight unit of execution, shares memory within a process         | Tasks within an app (e.g., handling multiple tabs in a browser) | Lightweight, requires synchronization |
| **Synchronous**       | Tasks run one after the other, blocking                               | Linear operations, easy to reason about         | Less efficient for I/O tasks |
| **Asynchronous**      | Tasks can start without waiting for others to complete                | Network calls, file I/O, event loops            | More efficient, non-blocking |
| **Concurrency**       | Multiple tasks in progress (may not run simultaneously)               | I/O-bound tasks (web servers, user interface)   | Time-slicing on single core |
| **Parallelism**       | Multiple tasks executed at the same time on different cores/machines  | CPU-bound tasks (matrix computations, simulations) | Requires multiple cores or machines |
| **Multithreading**    | Multiple threads within the same process, sharing memory              | I/O-heavy tasks (e.g., network services)        | Requires locks for data safety |
| **Multiprocessing**   | Multiple processes with separate memory spaces                        | CPU-heavy tasks (e.g., video rendering)         | Avoids shared resource issues |
| **Coroutines**        | Functions that can pause and resume (non-blocking)                    | Async operations (network calls, I/O)           | Efficient for async tasks  |
| **Subroutines**       | Functions that pass control to another function until complete        | Simple sequential execution                     | Simpler control flow      |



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
    * **Pro**: you never jump to a task that can’t progress
    * **Con**: a greedy task that never lets go can block everyone forever

* **Concurrency** (single core): running and managing two or more tasks (process, program, thread) in overlapping time periods
    * Achieved through context switching on a single CPU
		
* **Parallelism** (multi-core): running multiple tasks simultaneously
    * Achieved with multiple CPUs or multiple cores on a single CPU

* **Locks**

* **Multiprocessing / multithreading**

* **Coroutines / Subroutines**

## Threading vs Process management

## Concurrency vs Asynchronous 
* **Concurrent**: Focuses on dividing tasks across multiple threads or processes
* **Asynchronous**: Focuses on non-blocking operations and cooperative multitasking within a single thread
* Use **Concurrent** Programming for **CPU-bound** tasks and **Asynchronous** Programming for **I/O-bound** tasks