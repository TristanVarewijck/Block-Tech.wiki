## Ask yourself upon completion:

How does the app **instance work**?
 
_"Instances are the basic building blocks of App Engine, providing all the resources needed to successfully host your application. At any given time, your application can be running on one or many instances with requests being spread across all of them."_ 

What makes it possible you can do things like **app.get** or **app.listen**?

Wat het mogelijk maakt is je server in mijn geval de express.js. Because the app.get() is a function that routes the HTTP GET Requests to the path which is being specified with the specified callback functions (/index.html).

What are the **req** and **res** **parameters**?

`req` = is an object containing information about the HTTP request that raised the event.

`res` = In response to `req`, you use `res` to send back the desired HTTP response.

## resources

- [app.get](https://www.geeksforgeeks.org/express-js-app-get-request-function/#:~:text=The%20app.,the%20middleware%20to%20your%20application.) | GeeksforGeeks (2020)
- [req, res and parameters](https://stackoverflow.com/questions/4696283/what-are-res-and-req-parameters-in-express-functions#:~:text=3%20Answers&text=req%20is%20an%20object%20containing,parameters%20can%20be%20named%20anything.) | Stackoverflow (2011)
