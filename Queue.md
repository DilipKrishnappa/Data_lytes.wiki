# Queue
The Queue is a datatype used to have the variable size ordered collection of same datatypes in unpacked array format. used to insert the element in the array and delete the element in the array by both the ends. queue is like buffer used to model the first in first out(FIFO) and last in fast out (LIFO).

        `Syntax: data_type name[$];
                 data_type- data_type of queue element
                 name - name of the queue
                 [$] - declare the unbounded queue

There are two types of queue declaration
## 1. bounded
### The queue as the size limit. we need to provide the max value while declare the queue 
        `syntax: data_type name[$:255];
         Here $- first element
              255 - last element

![bounded queue](https://user-images.githubusercontent.com/110412474/186423427-f222976c-7179-40ac-83fb-0ae011222e72.jpg)

                            Fig.1: Bounded queue with push and pop operation
## 2. unbounded
###  The queue as no size limit.we do not provide an size of queue it is a variable size queue
    `syntax: data_type name[1:$];
     Here 1 - first element
          $ - last element
![unbounded queue](https://user-images.githubusercontent.com/110412474/186423948-b22286aa-8de7-4dde-9b0e-08bbdf394306.jpg)

                            Fig.2: Unbounded queue with push and pop operation                         
## Queue Methods
   ### size():
   Display the number of element in the queue if the queue is empty display the empty array. example: '{}
   
  ### insert(index, queue_element): 
  It is used to insert the queue element in the particular index position. 
  
  ### delete():
   It is used to delete the queue element of specified index position. 
![newqueue1](https://user-images.githubusercontent.com/110412474/186828089-8a0c6a3a-1301-42a4-ae97-21890aa8b40d.JPG)

                          Fig.1: Queue Method Example.1
 
  ### pop.front():
  It remove the queue element from the front of the queue and return the first queue element.

  ### pop.back():
  It remove the queue element from the back of th queue and return the queue last queue element.
  
  ### push.front():
  It insert the queue element to the front of the queue.
  
  ### push.back():
  It insert the queue element to the back of the queue.
  
![newqueue2](https://user-images.githubusercontent.com/110412474/186828222-396f58a1-fdb4-4e89-88a6-506185f9495a.JPG)

                             Fig.2:Queue Method Example.2
     

Method | Description
-- | --
size() | returns the number of items in the queue
insert() | inserts the given item at the specified index position
delete() | deletes the item at the specified index position
push_front() | inserts the given element at the front of the queue
push_back() | inserts the given element at the end of the queue
pop_front() | removes and returns the first element of the queue
pop_back() | removes and returns the last element of the queue

 

