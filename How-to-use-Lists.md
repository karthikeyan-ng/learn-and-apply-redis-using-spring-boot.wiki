**How to add values to the list?**  
`lpush tutorials java spring springboot`  ==> Lists are `0` index based.

**How to get values for the given positions?**
`lrange tutorials 0 1`  ==> This would return `springboot spring` values.  

**How to get all the values from the list?**  
`lrange tutorials 0 2`  ==> This would return `springboot spring java`  

FYI: `lpush` will add elements at the beginning of the list.  

**How to add elements at the end of the list?**  
`rpush tutorials redis`  
`lrange tutorials 0 3` ==> This would return `springboot spring java redis`  

FYI: `rpush` will add elements at the end of the list.  

**How to find the length of the list?**  
`llen tutorials`  ==> This would return `4`. Because there are 4 elements available.  

**How to set the value at the specified index?**  
`lset tutorials 2 AOP`  
`lrange tutorials 0 3` ==> This would display `springboot spring AOP redis`  

**How to use `lpop` and `rpop`?**  
`lpop` ==> remove and return the first element  
`rpop` ==> remove and return the last element  
`lpop tutorials` ==> This would return `springboot`  
`lrange tutorials 0 3` ==> This would display `spring AOP redis`  

`rpop tutorials` ==> This would return `redis`  
`lrange tutorials 0 2` ==> This would display `spring AOP`  

**How to use `ltrim`?**  
`ltrim` would trim an existing list. So that it will contain only the specified range of elements specified.  
`lpush numbers 1 2 3 4`  
`lrange numbers 0 3`  
`ltrim numbers 1 2`  
`lrange numbers 0 3` ==> This would return `3` and `2`  

**How to delete all the values from the list?**  
`del numbers`  
`lrange numbers 0 3` ==> This would return `empty list or set`  

**NOTE: If you want to get all the elements in the list without specifying range you can use `lrange numbers 0 -1`**  

 


