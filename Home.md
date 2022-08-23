# Array Manipulation Method
In the System Verilog the array Manipulation method are the built in method used to searching and ordering. The array manipulation method iterate through the each array element to evaluate the expression given by the with clause. The with clause is must for the some of the method and for some it is optional. "with" is refer to evaluate the existing array with the conditions.

## Array locator Method
we declare the array with some elements by using the array locator method we can filter the values of the existing array by using the with clause evaluation conditions and all the element satisfyingly the condition are put in an array or return the value. The array locator method uses the with clause  for the below methods

* ### find(): 
This method is used to find the value in the existing array based on with clause conditional expressions.

* ### find_index():
It is used to write the indices of all the element which satisfy the condition or given expressions.

* ### find_first():
write the first element which satisfy the given expression or condition and does not check the condition for other element in the array it will return only the first element
*
* ### find_first_index():
used to return the first index of an array based on the given condition 

* ### find_last():
return the last value of the array which satisfy the given expression the given expression is evaluate for whole existing array, then the resultant array last element is used to display.

* ###  find_last_index():
return the last index of the array which satisfy the given expression the given expression is evaluate for whole existing array, then the resultant array last element index is used to display.

# The Array Locator Method optional 'with' clause

* ### min():

write the element with minimum value or based on the condition that is evaluated to minimum.

* ### max():

write the element with maximum value or based on the condition that is evaluated to maximum.

* ### unique():

write the array element which are different values or  based on the unique expression/condition return the unique value.

* ### unique_index():

return the array element index whose values are different based on the unique expression/condition return the index of each different/unique values

# Array Ordering method

The Array ordering method used to sort the array in reverse manner, sort the element in ascending and descending order.

* ### Reverse():
Return the Array element in the reverse order.

* ### sort():
sort the array element in the ascending order.

* ### rsort():
sort the array elements in the descending order reverse of sort() method.

* ### shuffle():

Shuffle the order of the array element such that the index position of the existing array does not match with the resultant array. we can use the loop to shuffle the location of the array element.

# Array Reduction Method

* ### sum():

Return the output by adding the all the element in the existing array.

* ### product():

Return the output by multiplying the all the element in the existing array.

* ### and():

Return the output by doing the bitwise AND (&) operation to the all array element.

* ### or():

Return the output by doing the bitwise OR(|) operation for all array element.

* ### xor():

Return the output by doing the bitwise XOR(^) operation for all array element
