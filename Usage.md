# Usage

### 1. Create
```javascript
myCjs = new cjs.cjs();
```

### 2. Connect events
A handler is composed of 3 elements:

**name**: the name of the message to be sent/received.

**target**: the object that will emit a message 'name' to be propagated to the room.

**callback**: the function to be executed after the message is received.

With the following approach, we we add/remove viewer from the **scene**, we also add/remove its handlers. This is very flexible.

_**Can we add more than one callback and remove it for the same message??**_
_TogetherJS._listeners_ - yes, just have to keep track when adding handlers:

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

### 3. Join the party
```javascript
// join the party
myCjs.join('roomName');

// go home
myCjs.leave();
```

### 4. More
// on ready emit message

// on closed emit message

// on 