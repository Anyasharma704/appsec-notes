# IDOR — Essity Report #4205414 (Day 14)

- A low-privilege user could change the sequential orderId in the URL
  (.../loadOrder?orderId=444675, then 444674, 444673...) and read other
  customers' orders — names, emails, addresses.
- The server never checked if the logged-in user owned that order.
- This is IDOR / broken access control, not privilege escalation: the user
  stays a normal user but sees other people's data.
- Fix: the server must verify the user owns the requested order before
  returning data, never trust client-side parameters for authorisation,
  and use unpredictable IDs like UUIDs.

# The chain (DNS → TCP → HTTP → cookie)
- DNS finds the IP. TCP opens the connection (SYN → SYN-ACK → ACK, port 443).
- HTTP sends the request and gets the response back.
- After login, the server sends a session cookie; the browser sends it back
  each time so the server remembers who you are.
