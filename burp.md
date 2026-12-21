## Day 20 — Burp practice + User role can be modified in user profile
- Burp sits between browser and server. Proxy catches live traffic
  and records HTTP history. Repeater resends a saved request with
  edits. Intruder automates many variations.
- Intercept on only to catch one specific action; otherwise leave
  it off, browse normally, and use HTTP history + Repeater.
- Lab: updating my email sent { "email": "anya@test.com" } to the
  server. I added "roleid": 2 to that message in Burp and resent
  it. The server updated my email AND promoted my account to
  admin. Admin panel appeared; I deleted carlos. Lab solved.
- What the server trusted wrong: it accepted every field in the
  message, including a role field a normal user should never be
  able to set. The page never showed a role box, but the server
  never checked who was allowed to change it.
- Fix in code: only accept the fields the user is allowed to
  change (an allowlist, e.g. email only) and ignore or reject
  everything else. Role changes must require admin permission,
  checked on the server.
- This is vertical privilege escalation again: normal user ->
  admin, this time by adding a hidden field instead of guessing
  a URL.
