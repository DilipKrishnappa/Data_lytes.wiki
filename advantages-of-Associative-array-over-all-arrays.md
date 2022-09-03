# Advantages of Associative array over all arrays 

* The ‘exist’ method is used in the associative array to find the index element where this method is not used in associative and dynamic array.

code:  

    module associative;           
    int id[int];    
    int name[string];    
    int value[int];     
    initial    
    begin    
      id = '{4275:25, 4278:12};    
      name = '{"Dilip":12};    
      value = '{50000:25};  
      //check whether the name exist  
      name.exists("Dilip");  
      $display("the element exist= %0p", name);  
    end  
    endmodule 

OUTPUT:   
 
     run -all    
     the element exist= {"Dilip":12}   
     exit 

* In Dynamic array & queue  there is no such method like  **function exists(input index)** to find the array element if we use  **function exists(input index)** in dynamic array the following error is occur:
Dynamic array:    
code:  

      module dynamic;
      int dyn [];
      initial
       begin
      dyn = new[8];
      dyn = '{2,7,0,6,1,9,9,7};
      dyn.exists(0);
      $display("the element of the dyn=%0p", dyn);
      end
    endmodule 

OUTPUT:  

       -- Compiling module dynamic
        ** Error (suppressible): (vlog-13276) testbench.sv(7): Could not find field/method name (exists) in 'dyn' of 'dyn.exists'.  
        ** Error (suppressible): (vlog-13276) testbench.sv(7): Could not find field/method name (exists) in 'dyn' of 'dyn.exists.$0'.  
       End time: 02:35:57 on Sep 03,2022, Elapsed time: 0:00:00  
       Errors: 2, Warnings: 0  


Queue :

code:

    `module queue;
     int que[$];
     initial
    begin
      que = '{2,7,0,6,1,9,9,7};
      que.exists(0);
      $display("the element of the que=%0p", que);
    end
  endmodule

OUTPUT:  

    `-- Compiling module queue    
     ** Error (suppressible): (vlog-13276) testbench.sv(111): Could not find field/method name (exists) in 'que' of 'que.exists'.  
     ** Error (suppressible): (vlog-13276) testbench.sv(111): Could not find field/method name (exists) in 'que' of 'que.exists.$0'.  
     End time: 02:43:56 on Sep 03,2022, Elapsed time: 0:00:00
     Errors: 2, Warnings: 0

    