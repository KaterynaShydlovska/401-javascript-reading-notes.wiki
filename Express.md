### Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. The next middleware function is commonly denoted by a variable named next.

Middleware functions can perform the following tasks:

Execute any code.

1. Make changes to the request and the response objects.

2. End the request-response cycle.

3. Call the next middleware function in the stack.

4. If the current middleware function does not end the request-response cycle, it must call next() to pass control to the next middleware function. Otherwise, the request will be left hanging.

Routing refers to how an application’s endpoints (URIs) respond to client requests. For an introduction to routing, see Basic routing.

`// GET method route`

`app.get('/', function (req, res) {`

  `res.send('GET request to the homepage')`

`})`

`// POST method route`

`app.post('/', function (req, res) {`

  `res.send('POST request to the homepage')`

`})`

`app.all('/secret', function (req, res, next) {`

  `console.log('Accessing the secret section ...')`

  `next() // pass control to the next handler`

`})`


Route parameters are named URL segments that are used to capture the values specified at their position in the URL. The captured values are populated in the req.params object, with the name of the route parameter specified in the path as their respective keys.

 **Route path: /users/:userId/books/:bookId**
 **Request URL: http://localhost:3000/users/34/books/8989**
 **req.params: { "userId": "34", "bookId": "8989" }**


`npm install supertest --save-dev`
Once installed it can now be referenced by simply calling `require('supertest');`

### SuperTest works with any test framework.
### Anything you can do with superagent, you can do with supertest - for example multipart file uploads!

**HTTP Status Codes:**

1xx Informational

2xx Success

3xx Redirection

4xx Client Error

5xx Server Error