1. Proposed a novel algorithm for the ones DSL
2. Optimized existing round-robin algorithm
3. Uses queue for the operation
4. As of now two queue exist: a. global queue, b. private queue
5. Global queue consist of all the incoming nodes who are looking for the runtimes for their execution
6. Each runtime has its own private queue and respected private queues has the same configurations as of runtimes
7. In global queue all nodes arrange themselves in increasing order
