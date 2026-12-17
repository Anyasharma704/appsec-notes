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
