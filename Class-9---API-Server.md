### Express()
* Creates an Express application. The express() function is a top-level function exported by the express module.

* Var express = require(‘express’);
* Var app = express();


## Application
* The app object conventionally denotes the Express application. Create it by calling the top-level express()function exported by the Express module:
* Var expree = require(‘express’);
* Var app = express();
* App.get(‘/’, function(req,res){
* Res.send(‘hello world’);
*}):

* App.listen(3000);

### Mongoose

*Types of Middleware
*Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware. Document *middleware is supported for the following document functions. In document middleware functions, this refers to the document.


