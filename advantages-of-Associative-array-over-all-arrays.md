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

    