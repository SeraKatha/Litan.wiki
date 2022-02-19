### std::queue()
**Parameters**  

**Return value**  
Reference to a new Queue  

**Description**  
Creates a new and empty Queue  

--- 

### std::stack()
**Parameters**  

**Return value**  
Reference to a new Stack  

**Description**  
Creates a new and empty Stack  

--- 

### std::map()
**Parameters**  

**Return value**  
Reference to a new Map  

**Description**  
Creates a new and empty Map

--- 

### std::array()
**Parameters**  

**Return value**  
Reference to a new Array  

**Description**  
Creates a new and empty Array 

--- 

### std::push(container, elem)
**Parameters**:  
* container: Queue, Stack or Array
* elem: A value to push

**Return value**  
null  

**Description**  
Pushes value onto Stack.  
Pushed value to the end of the Queue.
Pushes value to the end of the Array.

--- 

### std::pop(container, elem)
**Parameters**  
* container: Queue, Stack or Array

**Return value**  
The popped value    

**Description**  
Pops and returns value from a Queue or Stack.
Removes and return last element of an Array. 

--- 

### std::peek(container)
**Parameters**  
* container: A Queue or Stack

**Return value**  
Any Value   

**Description**  
Returns top value of the Stack.  
Returns front value from Queue.  

--- 

### std::contains(map, key)
**Parameters**  
* map: A Map

**Return value**  
Bool  

**Description**  
Checks if a given _key_ is in the _map_

--- 