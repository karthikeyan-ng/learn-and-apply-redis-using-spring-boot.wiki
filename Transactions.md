## How to apply transactions?

**How to start executing your Redis command in a transaction mode?**  
`multi` ==> by executing this command, Redis will put each command in a Queue mode.  
`set num 10`  
`incrby num 10`  
`exec` ==> by executing this command, all your previous command executes one by one.

**How to discard your transaction?**  
`multi`  
`set num 10`  
`incrby num 10`  
`discard` ==> by executing this command, your previous statements will be discarded.  

**How to check that when you execute a command using transactions mode, suppose another client would have updated your value, how to perform safe execution?**  
`watch num`  
`multi`  
`decrby num 7`  
`exec`  ==> when you do execute command it would throw `(nil)` response. Because another client already modified your key. Why? Because of `watch`  

