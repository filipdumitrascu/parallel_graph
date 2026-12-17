# parallel_graph

A generic thread pool in C with POSIX threads, used to traverse a graph in parallel and add up
the values stored in its nodes, next to a serial version of the same traversal.

> The graph code (`os_graph.c`), the list header (`os_list.h`) and the serial traversal
> (`serial.c`) were provided as starter code; the thread pool (`os_threadpool.c`) and the parallel
> traversal (`parallel.c`) are my implementation.

## The thread pool

- **Task queue:** a list of tasks, each a function pointer and its argument, protected by a mutex.
- **Workers:** a fixed number of threads (4) take tasks from the queue and run them.
- **No busy waiting:** an idle worker sleeps on a condition variable and is woken with
  `pthread_cond_signal` when a task is enqueued.
- **Shutdown:** `wait_for_completion` wakes every worker with `pthread_cond_broadcast` once the
  queue is empty, then joins all the threads.

## The parallel traversal

- Each node starts as `NOT_VISITED`. Processing a node is a task: it adds the node's value to the
  sum, marks it `DONE`, and enqueues a new task for every neighbour that is still `NOT_VISITED`.
- A node is marked `PROCESSING` when its task is enqueued, so no node is counted twice even when
  several threads reach it at the same time.
- The sum and the node states are protected by one mutex.

## Input format

```
<number of nodes> <number of edges>
<value of node 0> <value of node 1> ...
<source> <destination>      (one line per edge)
```

## Build and run

```bash
cd src
make
./serial graph.in
./parallel graph.in
```

Building needs a `log` utility (`log/log.h`) from the starter code, which is not included in this repository.

## Possible improvements

- One mutex guards the whole task, so the workers mostly take turns; a lock per node, or atomic
  updates of the sum and of the node states, would let them really work in parallel.
