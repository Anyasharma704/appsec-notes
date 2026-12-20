## Unprotected admin functionality (Day 17)
- Normal user wiener, no admin link shown anywhere on the site.
- robots.txt leaked the admin panel address in a Disallow line:
  /administrator-panel.
- I went to /administrator-panel directly and the server let me in
  as a normal user — it never checked my role.
- Deleted carlos from the admin panel. Lab solved.
- What the server trusted wrong: it trusted that nobody would find
  the admin page because it wasn't linked. Hiding a page is not
  protecting it.
- Fix in code: check the user's role on the server on every request
  to admin pages and admin actions, not just in the page that shows
  the links. A normal user asking for /administrator-panel must get
  refused, however they got there.
- Vertical privilege escalation: a normal user reaching admin
  functions (going up). Horizontal is reaching another user's data
  at the same level (going sideways) — that's the Essity IDOR.
- Recon checklist for every new site: /robots.txt, /sitemap.xml,
  view page source, JavaScript files, common paths (/admin,
  /dashboard, /backup), Burp site map.



  ## User ID controlled by request parameter (Day 18)
- Logged in as wiener; my account URL had id=wiener in it.
- I changed the id to carlos myself and saw carlos's account page,
  including his API key. Lab solved without being told the steps.
- This is horizontal privilege escalation / IDOR: same level user,
  someone else's data.
- What the server trusted wrong: it trusted the id parameter I sent
  and showed that user's account without checking whether the
  account belonged to my session.
- Fix in code: never take the user identity from the request. Get
  the user from the session cookie, and on every request check that
  the requested object belongs to that user before showing it.
  2FA does not fix this — it only proves who logged in, it does
  not check ownership afterwards.
- AI dose: LLM sensitive information disclosure is similar to IDOR
  because another user's sensitive data leaks to someone who should
  not see it. It is different because the chatbot can leak without
  being asked for a specific person, from mixed context or RAG data
  without per-user access control, and the leak is unpredictable.
