# Usage

### 1. Create a cjs element on the client
```javascript
myCjs = new cjs.cjs();
```

### 2. Connect messages and handlers
```javascript
myHandler = {
  name: 'messageName',
  callback: function(message){window.console.log('messageName received! ' + message);};
}

myCjs.addHandler('name', function(object){window.console.log('name received! ' + object)});
```