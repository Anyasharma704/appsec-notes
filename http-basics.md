# HTTP Basics

- Request: what the browser sends to the server.
- Response: what the server sends back to the browser.
- GET: used to fetch details.
- POST: used to send details.
- 200: request was successful.
- 404: page not found.
- Host header: tells the server which specific website we want.


## Cookies

- After login, the server sends a cookie back with a session ID (Set-Cookie header).
- The browser stores it and sends it back with every new request.
- The server checks the session ID: valid = you can open the new page, invalid/expired = back to login.
