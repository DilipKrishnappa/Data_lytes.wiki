# Queue
The Queue is a datatype used to have the variable size ordered collection of same datatypes in unpacked array format. used to insert the element in the array and delete the element in the array by both the ends. queue is like buffer used to model the first in first out(FIFO) and last in fast out (LIFO).

        `Syntax: data_type name[$];
There are two types of queue declaration
## 1. bounded
### The queue as the size limit. we need to provide the max value while declare the queue
        `syntax: data_type name[$:255];
         Here $- first element
              255 - last element
## 2. unbounded
###  The queue as no size limit.we do not provide an size of queue it is a variable size queue
    `syntax: data_type name[1:$];
     Here 1 - first element
          $ - last element

## Queue Methods
   ### size():
   Display the number of element in the queue if the queue is empty display the empty array. example: '{}
   
  ### insert(index, queue_item):
  

 

