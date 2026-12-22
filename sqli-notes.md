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
  
