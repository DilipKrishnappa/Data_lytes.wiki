# Array Manipulation Method
In the System Verilog the array Manipulation method are the built in method used to searching and ordering. The array manipulation method iterate through the each array element to evaluate the expression given by the with clause. The with clause is must for the some of the method and for some it is optional. "with" is refer to evaluate the existing array with the conditions.

![Array Manipulation Method](https://user-images.githubusercontent.com/110412474/186419438-45f9dc16-d26b-4846-a7a1-ba8c3da67a46.jpg)
 
                                        Fig.1: Flow chart of Array Manipulation Method

## Array locator Method
we declare the array with some elements by using the array locator method we can filter the values of the existing array by using the with clause evaluation conditions and all the element satisfyingly the condition are put in an array or return the value. The array locator method uses the with clause  for the below methods

Example:  consider the array of five elements, 

array[5] = {"bangalore", "yelahanka", "maruthinagar", "oldtown", "newtown"};  

The ASCII value for b=098, y=121, m=109, o=111, n=110.  

Note: Here the comparison happens with the each ascii character of a string with the another string's of each ascii character sequentially. If the first ascii value of each character of a string is same, then it will compare the next ascii character of a string.  

* ### find(): 

This method is used to find the value in the existing array based on with clause conditional expressions.

Expression: result = array.find(check) with (check >="oldtown)"  
It will find the string from the existing array based on the condition (check >="oldtown) and print the output '{"yelahanka", "oldtown"}.


* ### find_index():
It is used to write the indices of all the element which satisfy the condition or given expressions.

Expression :  a = array.find_index(check) with (check =="yelahanka");  
It will find the index position of the string "yelahanka" and print the output index position of string "yelahanka" as '{1}

* ### find_first():
write the first element which satisfy the given expression or condition and does not check the condition for other element in the array it will return only the first element

Expression : result = array.find_first(check) with (check < "yelahanka" & check >= "newton" );
It will find the string which will satisfy the condition and return the first string from the output array as '{"oldtown"}   

* ### find_first_index():
used to return the first index of an array based on the given condition 

Expression: a = array.find_first_index(check) with (check < "yelahanka");  
It will find the index position of the string if the string match with the condition then it will print the index position of matched string it will not check for the other string character in the existing string it only print the first index position of an array  as'{0} 

* ### find_last():
return the last value of the array which satisfy the given expression the given expression is evaluate for whole existing array, then the resultant array last element is used to display.

Expression :  result = array.find_last(check) with (check < "oldtown");  
It will find all the array element which will match the condition and print only the last array element as '{"newtown"} 

* ###  find_last_index():
return the last index of the array which satisfy the given expression the given expression is evaluate for whole existing array, then the resultant array last element index is used to display.

Expression:  a = array.find_last_index(check) with (check < "oldtown");  
It will find all the index position of the element which will match the condition and print only the last array index position as '{4}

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


Method | Description
-- | --
find() | Returns all elements satisfying the given expression
find_index() | Returns the indices of all elements satisfying the given expression
find_first() | Returns the first element satisfying the given expression
find_first_index() | Returns the index of the first element satisfying the given expression
find_last() | Returns the last element satisfying the given expression
find_last_index() | Returns the index of the last element satisfying the given expression
max() | Return the element which as maximum value
min() | Return the element which as minimum value
unique() | Return the all elements which as unique value
unique_index() | Return the all index place which as unique value
reverse() | Reverse the order of array element
sort() | sort the array element in ascending order
rsort() | sort the array element in descending order
shuffle() | shuffle the array element such that the value of index is in Randomized order
sum() | return the sum of all the element
product() | return the product of all the element
and() | Return the bitwise AND(&) of all the element
or() | Return the bitwise OR of all the element in an array
xor() | Return the bitwise XOR(^) of all the element in an array