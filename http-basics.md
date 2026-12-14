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
## DevTools check 

- Homepage request: GET, 200 OK, no Set-Cookie — public pages don't need a session.
- Set-Cookie appears on login / My Account — server gives the browser a cookie to remember who is logged in.
- Cookie names and attributes only — never paste cookie values.
- ## Week 1 summary (Day 7)

- HTTP: browser sends a request (GET to fetch, POST to send), server sends back a response with a status code (200 OK, 404 not found).
- Cookies/sessions: after login, the server sends a cookie with a session ID via Set-Cookie; the browser sends it back with each request so the server remembers who is logged in.
- DevTools: homepage requests have no Set-Cookie; login/My Account requests do.
- First CTF: solved Unminify on CyLab Security Academy by unminifying JavaScript in DevTools.
- Cloud: least privilege — only the specific action needed, only for as long as needed; use MFA and temporary credentials.
- AI: prompt injection — input that tricks an LLM into following the attacker's instruction instead of its real one (direct, indirect via files/data, or unintentional).
  
