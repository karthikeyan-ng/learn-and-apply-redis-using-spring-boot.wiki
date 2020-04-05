## Hashes
Redis Hashes are maps between string field and String value. They represent the object types. In Redis, every hash can store up to more than 4 billion field value pairs.

**How to set a value in Hash?**  
`hset student name pascal`  

**How to get the value form the hash?**  
`hget student name` ==> This would return `pascal`  

**How to set Multiple Key-Value Paris?**  
`hmset student name Thomas gender Male grade A`  

**How to get Multiple Values?**  
`hmget student name gender` ==> This would return `Thomas Male`  
`hmget student name gender and grade` ==> This would return `Thomas Male (nil) A`. Because `and` is not available in the `key` group.

**How to get all Key-Value Paris?**  
`hgetall student`  

**How to check whether the given key exists?**  
`hexists student fees`  

**How to get all fields in a hash?**  
`hkeys student` ==> This would return all the fields `name`, `gender` and `grade`  

**How to get all values in a hash?**  
`hvals student` ==> This would return all the values `Thomas`, `Male` and `A`  

**How to delete one or more values in hash?**  
`hdel student name grade` ==> This would remove `name` and `grade` from student.  

**How to get numbers fields in a Hash?**  
`hlen student` ==> This would return `1`  

