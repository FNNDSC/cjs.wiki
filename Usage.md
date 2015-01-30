# Usage

### 1. Create
```javascript
myCjs = new cjs.cjs();
```

### 2. Connect
A handler is composed of 3 elements:

**name**: the name of the message to be sent/received.

**target**: the object that will emit a message 'name' to be propagated to the room.

**callback**: the function to be executed after the message is received.

```javascript
myHandler = {
  name: 'messageName',
  target: 'viewObject :)'
  callback: function(message){
    window.console.log('messageName received! ' + message);
  };
}

// add a handler
myCjs.add(myHandler);

// remove it
myCjs.remove('messageName');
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