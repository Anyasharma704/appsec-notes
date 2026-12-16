# CTF notes (Day 13)

## Insp3ct0r
- Trick: the flag was hidden in the page's code. I opened DevTools, refreshed the page so index.html loaded, and found it by inspecting the source.
- Flag: yes, got it.

## Old Sessions
- Trick: the site's sessions never expired, and /sessions leaked every active session token. I found the admin's session ID and replaced my own session cookie with it in DevTools (Application > Cookies), then refreshed the homepage as admin.
- This is session hijacking: the server trusts the cookie, so whoever holds the admin's cookie is treated as admin.
- Flag: yes, got it.
