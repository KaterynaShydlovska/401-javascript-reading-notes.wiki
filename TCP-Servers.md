**TCP (Transmission Control Protocol)** is a standard that defines how to establish and maintain a network conversation through which application programs can exchange data.
Together, TCP and IP are the basic rules defining the Internet.

TCP is a connection-oriented protocol, which means a connection is established and maintained until the application programs at each end have finished exchanging messages

What TCP is used for:

TCP is used for organizing data in a way that ensures the secure transmission between the server and client. It guarantees the integrity of data sent over the network, regardless of the amount.

What is the OSI model?

The Open Systems Interconnection (OSI) model is a conceptual model created by the International Organization for Standardization which enables diverse communication systems to communicate using standard protocols. In plain English, the OSI provides a standard for different computer systems to be able to communicate with each other.


Here is an example of TCP server in Node.js:


`var net = require('net');`
 
`// Configuration parameters`

`var HOST = 'localhost';`

`var PORT = 1234;`
 
`// Create Server instance `

`var server = net.createServer(onClientConnected);  `
 
`server.listen(PORT, HOST, function() {  `

  `console.log('server listening on %j', server.address());`

`});`
 
`function onClientConnected(sock) {  `

  `var remoteAddress = sock.remoteAddress + ':' + sock.remotePort;`

  `console.log('new client connected: %s', remoteAddress);`
 
  `sock.on('data', function(data) {`


    `console.log('%s Says: %s', remoteAddress, data);`

    `sock.write(data);`

    `sock.write(' exit');`

  `});`


  `sock.on('close',  function () {`

    `console.log('connection from %s closed', remoteAddress);`

  `});`

  `sock.on('error', function (err) {`

    `console.log('Connection %s error: %s', remoteAddress, err.message);`

  `});`

`};`


TCP Client:

`var net = require('net');`
 
`var HOST = 'localhost';`

`var PORT = 1234;`
 
`var client = new net.Socket();`
 
`client.connect(PORT, HOST, function() {`

    `console.log('Client connected to: ' + HOST + ':' + PORT);`

    `// Write a message to the socket as soon as the client is connected, the server will receive it as message from the client `

    `client.write('Hello World!');`
 
`});`
 
`client.on('data', function(data) {    `

    `console.log('Client received: ' + data);`

     `if (data.toString().endsWith('exit')) {`

       `client.destroy();`

    `}`

`});`
 
`// Add a 'close' event handler for the client socket`

`client.on('close', function() {`

    `console.log('Client closed');`

`});`
 
`client.on('error', function(err) {`

    `console.error(err);`

`});`