# Authentication (Day 15)

- Authentication = who are you? Authorization = what are you allowed to do?
- Lab: Username enumeration via different responses (PortSwigger, Apprentice)
- The login page leaked whether a username was real: fake usernames got
  "Invalid username", the real one got "Incorrect password".
- I used Burp Intruder (Sniper) with the candidate usernames list and
  sorted by Length / response to find the real username.
- Then I brute-forced the password with the candidate passwords list.
  Wrong passwords returned 200 (login page again), the correct one
  returned 302 (redirect to the account page).
- Fix: the server should give the same generic error message for both
  wrong username and wrong password, so it leaks nothing.


  ## 2FA simple bypass (Day 16)
- Normal flow: login -> 2FA code by email -> /my-account
- I logged in as carlos, skipped the 2FA page by changing the URL
  directly to /my-account, and the server let me in.
- What the server trusted wrong: it gave me a logged-in session after
  the password step and trusted me to complete 2FA before visiting
  account pages. It never checked on the server that 2FA was done.
- Fix in code: mark the session as "2FA pending" after password login,
  and block every account page server-side until the correct 2FA code
  is verified. Never rely on the browser following the steps in order.
- If a session cookie is stolen, the attacker is treated as that user
  without needing the password or 2FA at all — the cookie IS the proof
  of login, which is why Old Sessions worked.
