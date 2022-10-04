1. Proposed a novel algorithm for the ones DSL
2. Optimized existing round-robin algorithm
3. Uses queue for the operation
4. As of now two queue exist: a. global queue, b. private queue
5. Global queue consist of all the incoming nodes who are looking for the runtimes for their execution
6. Each runtime has its own private queue and respected private queues has the same alloted memory as of runtimes
7. In global queue all nodes arrange themselves in increasing order

## Lets's understand step by step through example
1. 
![step-1 excalidraw](https://user-images.githubusercontent.com/58654018/193727144-96c9fc12-cb77-4040-b7ac-fa410637daaf.png)

* In first step we have taken 2 runtimes, label them as one and two and alot them memory, in sorted way. Each runtime has its own private queue and have same alloted memory as of runtime. 
* First our algorithm sort the global queue, here our sorted queue is [10, 25, 50, 70] then it selects the highest memory consumption node and check whether we have that much amount of memory available in any of our available runtimes, I am discussing all four cases here which may be arise:

  > if no runtime available then simply show message "Sorry we don't have available resource in our runtime.

  > if runtime A memory > node's memory, then assign it to runtime A
  
  > if runtime B memory > node's memory, then assign it to runtime B
     
  > if runtime A memory = runtime B memory, then select according to label and remember it

  > in this example runtime B is selected because it satisfying all the conditions 

* After selecting remember the runtime, because in same runtime we need to add more suitable nodes

2. 
![step-2 excalidraw](https://user-images.githubusercontent.com/58654018/193730715-7405fc88-ba2c-4124-9506-7f8f737e06f5.png)

* Now you could easily understand from this image i.e.after pushing node of 70 mb in runtime B, the available memory is 30 mb so we need to select from the remaining nodes having memory <= remaining memory in runtime B, and push it into the runtime B 

* Here again following cases might be arise:
     
    > if none of the node present in that remaining range, then select the next highest number in the node and push it down into the   runtime         having memory >= selected node

    > if there are small multiple nodes present in the global queue and making the sum <= selected runtime's remaining memory, then push it down to the respected private queue

3. 
![step-3 excalidraw](https://user-images.githubusercontent.com/58654018/193894704-91f4abee-0e85-4b74-a8d2-b26a1941172c.png)


* Now the remaining memory in runtime B is 5 mb but we don't have any present node in that range, so we select the greater node(50 mb in this case) which will consume memory <= present runtime's memory

4.
![step-4 excalidraw](https://user-images.githubusercontent.com/58654018/193897120-1e331ed7-6245-4efd-95e0-9884a3d1d3c4.png)


* Private queue's of both runtimes are full, none of the node is able to move into the private queue so we pushed the all elements present inside the private queue into the runtimes and again updated the runtime's memory status.

* When the private queue gets cleared we again changed the status of memory of private queue and make them same as it was in the beginning, so that we again perform the operations for the remaining nodes in the global queues.

5. 
![step-5 excalidraw](https://user-images.githubusercontent.com/58654018/193900193-8d297522-eaa0-4a38-988d-19c70f72b4da.png)

* Again same steps will perform until global queue becomes empty.

6. 
![step-6 excalidraw](https://user-images.githubusercontent.com/58654018/193900542-5e408843-c9f3-4a43-874a-31cd01ba5fb0.png)
 
* this is the final step, and here you can see that global queue becomes empty and all our nodes was executed successfully.


## Why this technique ?

* This hybrid approach based on both symmetric and asymmetric multiprocessing and also consist of round-robin algorithm. 
* After following this workflow you could easily note that when the private queue's of each runtime gets fully loaded, then it will move forward to their respected runtimes. 
* Private queue will increase the throughput of the scheduling, this means until the current tasks are executing inside the runtime, the private queue loads the next set of suitable tasks to be perform on the runtime. 
* We tried to decrease the idle state time of the runtime. And this technique mostly covered all the edge cases.
* There is less memory wastage inside the runtimes. 
* Resources should be allocated properly

## Future Work

* Currently we are mainly focused on the memory constraints only, we need to consider more constraints 
* More constrains means more queues, like a private queue
* There is chance of non-terminating tasks also, so we can take label from user as input
* If it is non-terminating task then we can assign fixed memory block in the runtime and update the size
* Same with the I/O, if any task is demanding for the I/O devices then we can make another queue for such tasks, and checks for the same in available runtimes.
  
  
 
 

