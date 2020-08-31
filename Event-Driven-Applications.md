For the most recognizable example of Event-Driven Programming for people at any level of programming skill, we’ll turn to our old friend The Web Browser.

Every time you interact with a webpage through it’s user interface, an event is happening. When you click a button a click event is triggered. When you press a key a keydown event is triggered. These events have associated functions that, when triggered, are executed to make a change to the user interface in some way.

Event-Driven Programming makes use of the following concepts:

An Event Handler is a callback function that will be called when an event is triggered.
A Main Loop listens for event triggers and calls the associated event handler for that event.


`const EventEmitter = require('events').EventEmitter;`

`const chatRoomEvents = new EventEmitter;`

`function userJoined(username){`

  `// Assuming we already have a function to alert all users.`

  `alertAllUsers('User ' + username + ' has joined the chat.');`

`}`

`// Run the userJoined function when a 'userJoined' event is triggered.`

`chatRoomEvents.on('userJoined', userJoined);`

`function login(username){`

  `chatRoomEvents.emit('userJoined', username);`
`}`

**Removing Listeners**

There will likely come a time when you want to remove an event listener from an event. This could be for performance reasons (the event is no longer needed) or to avoid memory leaks (if an event listener references an object that is no longer needed, it won’t be able to be garbage-collected. This can lead to a build up of unnecessary objects).

All of that headache can be avoided if we rewrite the code like so:

`const EventEmitter = require('events').EventEmitter;`

`const chatRoomEvents = new EventEmitter;`

`function displayMessage(message){`

  `document.write(message);`
`}`

`function userJoined(username){`

  `chatRoomEvents.on('message', displayMessage);`

`}`

`chatRoomEvents.on('userJoined', userJoined);`

Now if we want to remove the displayMessage function from the message event’s list of handlers:

`chatRoomEvents.removeListener('message', displayMessage);`