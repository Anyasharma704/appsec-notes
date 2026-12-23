## Day 22 — SQL injection: WHERE clause, hidden data
- SQL injection: the application glues user input into a database
  query, so input stops being data and becomes part of the
  question. Data becoming instructions.
- Normal query: SELECT * FROM products WHERE category = 'Gifts'
  AND released = 1. Unreleased products stay hidden.
- I changed the category in the URL to ' OR 1=1-- and the query
  became: WHERE category = '' OR 1=1--' AND released = 1
- The ' closes the expected text, OR 1=1 is always true, and --
  comments out the rest, so AND released = 1 is ignored.
  Result: every product shown, including hidden ones. Lab solved.
- Burp was not needed because the input was in the URL. Burp is
  needed when input is sent in the background (login forms,
  search boxes) — catch the request, inject there.
- What the server trusted wrong: it trusted user input as part of
  the query itself instead of treating it as plain data.
- Fix in code (Day 25 will do this hands-on): parameterised
  queries — the query structure is fixed, user input is sent
  separately as data and can never become instructions.
  ## Day 23 — SQL injection: login bypass
- Login query: SELECT * FROM users WHERE username = 'wiener'
  AND password = 'peter'. Both must match to log in.
- I typed administrator'-- as the username and anything as the
  password. The ' closed the username text and -- commented out
  AND password = 'x', so the password was never checked.
- Logged in as administrator without knowing the password.
- Same bug as Day 22: user input glued into the query becomes
  instructions. Yesterday it hid a product filter; today it hid
  the password check.
- Fix: parameterised queries (Day 25 hands-on) — input sent as
  data only, never as part of the query structure.
  
## Day 24 — SQL injection: UNION attacks
- UNION sticks a second SELECT query's results onto the first
  query's results, so data from other tables appears on the page.
- Two rules: same number of columns, compatible data types.
- Counting columns, NULL method: ' UNION SELECT NULL-- then add
  NULLs until the error disappears. NULL is an empty value that
  fits every type, so only a wrong count errors. The number of
  NULLs that works = the number of columns.
- ORDER BY method also counts: ' ORDER BY 1--, 2--, 3-- until
  error; first error means you passed the real column count.
- Syntax: ' closes the expected text so input becomes SQL,
  UNION attaches a second query, SELECT fetches, NULL,NULL are
  the empty compartments, -- comments out the rest.
- Retrieving data: ' UNION SELECT username, password FROM users--
  (padded with NULL if more columns) showed usernames and
  passwords on the product page. Logged in as administrator.
- If only one text column: concatenate, e.g.
  username || '~' || password gives administrator~password.
- Fix: parameterised queries — input as data only, never query
  structure. Same fix as Days 22-23.

  ## Day 25 — Fix it: parameterised queries
- Vulnerable: f-string glues input into the SQL text before the
  database sees it, so input can become instructions
  (' OR 1=1-- returned even unreleased rows).
- Safe: ? placeholder in fixed SQL, value passed separately as a
  tuple (category,). Question shape locks first; input is only
  ever data, never query structure.
- Tested in Python/SQLite: safe("Gifts") -> [('Bear',)];
  safe("' OR 1=1--") -> [].
- What the server trusted wrong (Days 22-24): it glued user input
  into the query, so data became instructions.
- Fix in code: parameterised queries — ? plus tuple.
- Blocklists are weaker: they break legit input like Kids' Toys
  and attackers can write attacks many ways; parameterisation
  removes the whole class of bug.
  
