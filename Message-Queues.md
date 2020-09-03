Writing a chat application with popular web applications stacks like LAMP (PHP) has normally been very hard. It involves polling the server for changes, keeping track of timestamps, and it’s a lot slower than it should be.

Sockets have traditionally been the solution around which most real-time chat systems are architected, providing a bi-directional communication channel between a client and a server.

This means that the server can push messages to clients. Whenever you write a chat message, the idea is that the server will get it and push it to all other connected clients.

Joining and leaving
You can call join to subscribe the socket to a given channel:

`io.on('connection', socket => {`

  `socket.join('some room');`

`});`

And then simply use to or in (they are the same) when broadcasting or emitting:

`io.to('some room').emit('some event');`

You can emit to several rooms at the same time:

`io.to('room1').to('room2').to('room3').emit('some event');`

Sample use cases

broadcast data to each device / tab of a given user

`io.on('connection', async (socket) => {`

  `const userId = await fetchUserId(socket);`

  `socket.join(userId);`

  `// and then later`

  `io.to(userId).emit('hi');`

`});`


Disconnection

Upon disconnection, sockets leave all the channels they were part of automatically, and no special teardown is needed on your part.

You can fetch the rooms the Socket was in by listening to the disconnecting event:

 `io.on('connection', socket => {`

   `socket.on('disconnecting', () => {`

    `const rooms = Object.keys(socket.rooms);`

    `// the rooms array contains at least the socket ID`

  `});`

  `socket.on('disconnect', () => {`

    `// socket.rooms === {}`

  `});`

`});`


