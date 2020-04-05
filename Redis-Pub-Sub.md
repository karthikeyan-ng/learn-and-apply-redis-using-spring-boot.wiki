## Redis Pub-Sub send a message

**How to subscribe to a specific channel?**  
* Open a Redis CLI and enter the following command. 
    * **`subscribe weather`** This would display `Reading messages... (press Ctrl-C to quit)`. 
    * In this way you can subscribe specific topic `weather`. 
* Open another Redis CLI and enter the following command. 
   * **`psubscribe weath*`** 
   * By using this command you can subscribe the topic using Regular Expression ex: `weath*`  
* Open another Redis CLI for publishing a message.  
   * **`publish weather "Welcome to weather channel"`** 
   * Once you publish a message, the subscriber in another two CLI will get message `Welcome to weather channel`  




