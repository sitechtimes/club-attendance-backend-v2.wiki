# [Overview of Middlewares](https://github.com/sitechtimes/club-attendance-backend-v2/tree/b0e15fc6b8d79abc1f2856e8ac43b775edce6e15/src/middleware)
Middleware functions are functions that have access to the [request object](https://expressjs.com/en/4x/api.html#req) (req), the [response object](https://expressjs.com/en/4x/api.html#res) (res), and the next middleware function in the application’s request-response cycle. The next middleware function is commonly denoted by a variable named next.

Middleware functions can perform the following tasks:

Execute any code.
Make changes to the request and the response objects.
End the request-response cycle.
Call the next middleware function in the stack.
If the current middleware function does not end the request-response cycle, it must call next() to pass control to the next middleware function. Otherwise, the request will be left hanging.

## Attendance


## ClubData 


## ClubMeta


## UpdateQRCode