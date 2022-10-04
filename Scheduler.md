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

* Here again 4 cases might be arise:
     
                  > if none of the node present in that remaining range, then select the next highest number in the node and push 
                    it down into the runtime having memory >= selected node

                  > if there are small multiple nodes present in the global queue and making the sum <= memory of remaining runtimes
 
 

