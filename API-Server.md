**router.param(name, callback)**

Adds callback triggers to route parameters, where name is the name of the parameter and callback is the callback function. Although name is technically optional, using this method without it is deprecated starting with Express v4.11.0 (see below).

The parameters of the callback function are:

req, the request object.

res, the response object.

next, indicating the next middleware function.

The value of the name parameter.

The name of the parameter.

**router.route(path)**

Returns an instance of a single route which you can then use to handle HTTP verbs with optional middleware. Use router.route() to avoid duplicate route naming and thus typing errors.

Building on the router.param() example above, the following code shows how to use router.route() to specify various HTTP method handlers.

**Middleware** (also called pre and post hooks) are functions which are passed control during execution of asynchronous functions. Middleware is specified on the schema level and is useful for writing plugins.

Types of Middleware
Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware. Document middleware is supported for the following document functions. In document middleware functions, this refers to the document.

_validate_

_save_

_remove_

_updateOne_

_deleteOne_

_init (note: init hooks are synchronous)_

Subdocuments are documents embedded in other documents. In Mongoose, this means you can nest schemas in other schemas. Mongoose has two distinct notions of subdocuments: arrays of subdocuments and single nested subdocuments.

**Subdocuments** are similar to normal documents. Nested schemas can have middleware, custom validation logic, virtuals, and any other feature top-level schemas can use. The major difference is that subdocuments are not saved individually, they are saved whenever their top-level parent document is saved.

**Subdocuments versus Nested Paths**

In Mongoose, nested paths are subtly different from subdocuments. For example, below are two schemas: one with child as a subdocument, and one with child as a nested path.

`// Subdocument`

`const subdocumentSchema = new mongoose.Schema({`

  `child: new mongoose.Schema({ name: String, age: Number })`

`});`

`const Subdoc = mongoose.model('Subdoc', subdocumentSchema);`

`// Nested path`

`const nestedSchema = new mongoose.Schema({`

  `child: { name: String, age: Number }`

`});`

`const Nested = mongoose.model('Nested', nestedSchema);`
