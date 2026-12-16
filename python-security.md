# Python for security (Day 12)

- Python script using `requests` to send an HTTP request and print the status code and headers.
- Code:
  import requests
  r = requests.get("https://example.com")
  print("Status:", r.status_code)
  print(r.headers)
- I ran it in the Python REPL (the file run said "can't open file", so I ran it interactively instead).
- Why it matters: a human can test 10 URLs an hour, a script can test 10,000. Python is how security work gets automated.
