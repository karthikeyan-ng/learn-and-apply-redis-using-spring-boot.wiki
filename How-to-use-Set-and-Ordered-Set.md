## Sets 

* Sets are Unordered collection of a unique string
* Sets do not allow repetition of data in a key

**How to add elements into the set?**  
`sadd emails member1 member2 member3`  

**How to display all the set members (elements)?**  
`smembers emails` ==> This would display all the values.  

**How to get the size of the set?**  
`scard emails`. ==> This would display `3`  

**How to do union and the intersection with the set?**  
`sadd newemails member3 member4 member5`  
Find the differences between two sets:  
`sdiff emails newemils` ==> return `member1 member2`  
`sdiff newemails emails` ==> return `member5 memmber4`  

Get the union of two sets:  
`sunion emails newemails` ==> This would group all the elements from `emails` and `newemails`  

Get the intersection of two sets:  
`sinter emails newemails` ==> This would display common elements between given sets.  

**How to remove the element from the set?**  
`spop emails` ==> This would remove and return the element from TOP position.  
`srem newemails member5 member4` ==> This would remove multiple elements from the set.  
`smembers newemails`

## Working with SortedSet

**How to add elements to the SortedSet?**  
`zadd names 10 pascal 20 Thomas 30 sara`  

**To view elements from the Ordered set**
`zrange names 0 -1`

**To get the element size of the Ordered set**  
`zcard names`

**How to view the elements with its score?**  
`zrange names 0 -1 WITHSCORES` ==> This would display the element value and its score `10`, `20`, `30`  

**How to get elements count?**  
`zcount names -inf +inf` ==> This would display `3`  

**How to determine the index of a Sorted Set?**
`zrank names sara` ==> This would display the index number.

**How to get the score of the given element?**  
`zscore names sara` ==> This would display `30`  

**How to remove an element from the Sorted Set?**  
`zrem names sara` ==> return `1`  



