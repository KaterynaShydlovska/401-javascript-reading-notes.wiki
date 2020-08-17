### HTTP stands for Hypertext Transfer Protocol. It's a stateless, application-layer protocol for communicating between distributed systems, and is the foundation of the modern web. As a web developer, we all must have a strong understanding of this protocol.

HTTP allows for communication between a variety of hosts and clients, and supports a mixture of network configurations.

Communication between a host and a client occurs, via a request/response pair. The client initiates an HTTP request message, which is serviced through a HTTP response message in return. We will look at this fundamental message-pair in the next section.

### What is REST?

REST is acronym for REpresentational State Transfer. It is architectural style for distributed hypermedia systems and was first presented by Roy Fielding in 2000 in his famous dissertation.

Guiding Principles of REST

1. Client–server 
2. Stateless
3. Cacheable
4. Uniform interface 
5. Layered system
6. Code on demand (optional) 

The key abstraction of information in REST is a resource. Any information that can be named can be a resource: a document or image, a temporal service, a collection of other resources, a non-virtual object (e.g. a person), and so on.

# REST != HTTP

Swagger allows you to describe the structure of your APIs so that machines can read them. by reading your API’s structure, we can automatically build beautiful and interactive API documentation. We can also automatically generate client libraries for your API in many languages and explore other possibilities like automated testing. Swagger does this by asking your API to return a YAML or JSON that contains a detailed description of your entire API. 

Below is a table summarizing recommended return values of the primary HTTP methods in combination with the resource URIs:

| HTTP | Verb	CRUD |	Entire Collection (e.g. /customers) | Specific Item (e.g. /customers/{id}) |
------- ------------- -------------------------------------- -------------------------------------------------------------------------------
| POST | Create	201 (Created), 'Location' header with link to /customers/{id} containing new ID. | 404 (Not Found), 409 (Conflict) if resource already exists..|
GET	Read	200 (OK), list of customers. Use pagination, sorting and filtering to navigate big lists.	200 (OK), single customer. 404 (Not Found), if ID not found or invalid.
PUT	Update/Replace	405 (Method Not Allowed), unless you want to update/replace every resource in the entire collection.	200 (OK) or 204 (No Content). 404 (Not Found), if ID not found or invalid.
PATCH	Update/Modify	405 (Method Not Allowed), unless you want to modify the collection itself.	200 (OK) or 204 (No Content). 404 (Not Found), if ID not found or invalid.
DELETE	Delete	405 (Method Not Allowed), unless you want to delete the whole collection—not often desirable.	200 (OK). 404 (Not Found), if ID not found or invalid.

| List of HTTP Request methods| 
| Method  | Description	 | Has body? |
|-------  |   -----------|  ----------------------------------------------------------------------------------------------------------------
| CONNECT | This specification reserves the method name CONNECT for use with a proxy that can dynamically switch to being a tunnel (e.g. SSL tunneling).| No |
| DELETE | The DELETE method requests that the origin server delete the resource identified by the Request-URI.	| No |
| GET | The GET method retrieves whatever information (in the form of an entity) is identified by the Request-URI.| No |
| HEAD | The HEAD method is identical to GET except that the server MUST NOT return a message-body in the response. | No |
| OPTIONS | The OPTIONS method represents a request for information about the communication options available on the request/response chain identified by the Request-URI.| No |
| POST | The POST method is used to request that the origin server accept the entity enclosed in the request as a new subordinate of the resource identified by the Request-URI in the Request-Line. | Yes |
| PUT | The PUT method requests that the enclosed entity be stored under the supplied Request-URI. | Yes |
| TRACE | The TRACE method is used to invoke a remote, application-layer loop-back of the request message. | No |


