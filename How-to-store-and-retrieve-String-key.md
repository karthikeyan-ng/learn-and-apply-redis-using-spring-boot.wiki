**How to store a String key? Here `student` is a key `pascal` is a value associated with the key `student`**   
`set student pascal`  

**How to get a value from the key? The below command would return `pascal`**  
`get student`  

**Try to set another value for the key `student`? In this way, it would override the existing value `pascal`. You would get `thomas`**  
`set student thomas`

Let us try this scenario, where `student` key has to store `first name` and `last name`  
`set student Thomas Hassee`  ==> In this case Radis would throw a syntax error. Because Redis accept one key and a value associated with the given key. Hence, it is not able to recognize the second value `Hassee`.

**How do you store both `first name` and `last name` for the given key?**  
`set student "Thomas Hassee"`  ==> Now, if you execute `get student` it would return `Thomas Hassee`  

Suppose, if you would like to store more `student` then the existing solutions don't support. Then How to store many students using a better key? The answer would be `student:student_id`  
`set student:1 Sara`  
`set student:2 Christof`  
`set student:3 Mark`  
`get student:1` would return value `Sara`  

**How to display all the keys?**  
`keys *`  ==> It would display all the available keys.  

**How to display keys which are associated with the given pattern?**  
`keys stu*`  ==> It would display all the keys which are starts with `stu`

**How to set a timeout for a key?**  
`set student:4 test EX 25`  
`get student:4` ==> It would display the value of the key  

**How to check the remaining time for the key?**  
`ttl student:4`  ==> It would display the remaining time for the key. If you see any negative value (-2) then your key already expired. After your key expired, if you query your key `get student:4` it would display `nil`.

**How to check if the key does not exist when you set? Using `NX` option**  
`set mykey redis EX 20 NX`

**How to check if the key does exist when you set? Using `XX` option**  
`set student:4 redis EX 20 XX`

**How to check the given key exist or not?**  
`EXist mykey`  ==> This would return a `0 | 1`  

**How to append additional value to the existing `key`?**  
`set testkey testvalue`  
`append testkey " additional"`  
`get testkey`  ==> This would return `testvalue additional`  

**How to check the given `key` value length?**  
`strlen testkey`  ==> This would return `(integer) 20`  

**How to do increment and decrement on the given value?**  
`set mykey 10`  
`inc mykey`  ==> This would increment the existing value + 1 = 11  
`incby mykey 10` ==> This would increment the existing value with the given value `10` = `21`  
`decr mykey` ==> This would decrement the existing value - 1 = 20  
`decrby mykey 10` ==> This would decrement the existing value with the given value `10` = `10`  

**How to do a `range` activity?**  
`set rangekey rangeone`  
`setrange rangekey 5 two` ==> `5` is an offset and `two` is a new which is starting at 5  
`get rangekey` ==> would display an updated value `rangetwo`    

`getrange rangekey 5 8` ==> This is nothing but a substring. Here `5` is start `8` is an end position.  

**How to set and get multiple key and value in a single command?**  
`mset firstkey firstvalue secondkey secondvalue`  
`get firstkey` ==> This would return `firstvalue`  
`mget firstkey secondkey` ==> This would return both value from `firstkey` and `secondkey`







