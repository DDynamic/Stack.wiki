### Respond to Message
```javascript
msg.reply('Hello there!');
```

### Send a Direct Message to the Command Sender
```javascript
msg.author.send('Hello there!');
```

### Multiply Two Arguments
`s! command 2 5`
```javascript
var number = args[0] * args[1];

msg.reply('Your number is: ' + number);
```

### Return a cat picture/make an HTTP request
```javascript
request('http://aws.random.cat/meow', function (error, response, body) {
    msg.reply(body['file']);
});
```