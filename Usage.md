# Usage

### 1. Create
```javascript
myCjs = new cjs.cjs();
```
### 2. Join the party
```javascript
// join the party
myCjs.join('roomName',
           function(){
             window.console.log("room ready! should I push data or as for data?");
           });

// go home
myCjs.leave(function(){
              window.console.log("you left the room, anything else I can do for you sir?");
            });
```

### 3. Connect events
A handler is composed of 3 elements:

**name**: the name of the message to be sent/received.

**target**: the object that will emit a message 'name' to be propagated to the room.

**callback**: the function to be executed after the message is received.

With the following approach, we we add/remove viewer from the **scene**, we also add/remove its handlers. This is very flexible.

**!IMPORTANT! We need to keep track of each handler to be able to remove it properly.**

Maybe id can just be the target's ID.

```javascript
var handlers = [];

myHandler = {
  id: 'myHandlerID',
  name: 'messageName',
  target: 'viewer1'
  callback: function(message){
    window.console.log('messageName received! ' + message);
  };
}

// add a handler
myCjs.add(myHandler);
handlers.push(id);

// remove it
handlerIndex = handlers.indexOf("myHandlerID");
myCjs.remove('messageName', handlerIndex);
```
### 4. Data synchronization

// This is the person who created the room. It might be useful to synchronize a scene when more users enter the room.
// makes everything more complicated and bandwith not an issue.

1. Owner creates the room
2. On ready, uploads the data to a shared location
3. On uploaded, send a message to everybody in the room so they can grab it.
4. Somebody else joins, sends a message "getData/syncData"
5. Receives a message and knows how to handle it.
6. How do we handle viewer specific data...?