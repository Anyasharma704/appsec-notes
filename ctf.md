# CTF notes (Day 13)

## Insp3ct0r
- Trick: the flag was hidden in the page's code. I opened DevTools, refreshed the page so index.html loaded, and found it by inspecting the source.
- Flag: yes, got it.

## Old Sessions
- Trick: the site's sessions never expired, and /sessions leaked every active session token. I found the admin's session ID and replaced my own session cookie with it in DevTools (Application > Cookies), then refreshed the homepage as admin.
- This is session hijacking: the server trusts the cookie, so whoever holds the admin's cookie is treated as admin.
- Flag: yes, got it.


## Day 21 — CTF + Week 3 review
- Cookies (CyLab): the site trusted a cookie value stored in my
  browser. Changing the number changed what the server showed me,
  and one value gave the flag. This works when the server stores
  meaningful data in the cookie and trusts it. It does not work
  when the cookie is only a random session ID and the real data
  stays on the server, or when the cookie is signed.
- where are the robots (CyLab): started with the recon checklist,
  /robots.txt leaked a hidden path in a Disallow line, went there
  directly and got the flag. Same lesson as Day 17.
- Week 3 in one line: authentication is who you are, access
  control is what you may do, and every bug this week was the
  server trusting the client instead of checking itself —
  2FA not enforced, admin page only hidden, IDOR ownership not
  checked, role field accepted from a normal user.
- Burp: Proxy catches and records traffic, Repeater resends one
  edited request, Intruder automates many variations.
- Cloud dose: an S3 bucket leaking files is access control in the
  cloud — who is allowed to read this bucket — same question as
  who is allowed to read this account page.

## Day 21 — CTF + Week 3 review
- Cookies (CyLab): the site trusted a cookie value stored in my
  browser. Changing the number changed what the server showed me,
  and one value gave the flag. This works when the server stores
  meaningful data in the cookie and trusts it. It does not work
  when the cookie is only a random session ID and the real data
  stays on the server, or when the cookie is signed.
- where are the robots (CyLab): started with the recon checklist,
  /robots.txt leaked a hidden path in a Disallow line, went there
  directly and got the flag. Same lesson as Day 17.
- Week 3 in one line: authentication is who you are, access
  control is what you may do, and every bug this week was the
  server trusting the client instead of checking itself —
  2FA not enforced, admin page only hidden, IDOR ownership not
  checked, role field accepted from a normal user.
- Burp: Proxy catches and records traffic, Repeater resends one
  edited request, Intruder automates many variations.
- Cloud dose (AWS S3): a bucket must not be public — a policy
  with "Principal": "*" lets anyone read the files. Block Public
  Access is the safety switch. Least privilege, disable ACLs and
  use policies, IAM roles with temporary credentials instead of
  stored keys, encryption at rest and HTTPS in transit, logging
  with CloudTrail. A leaking bucket is IDOR in the cloud: who is
  allowed to read this, answered wrong.
