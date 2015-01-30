# Usage

### 1. Create a cjs element on the client

`myCjs = new cjs.cjs();`

### 2. Connect messages and handlers
`myHandler = {`
`  name: 'messageName',`
`  callback: function(message){window.console.log('messageName received! ' + message);};`
`}`
``
`myCjs.addHandler('name', function(object){window.console.log('name received! ' + object)});`
