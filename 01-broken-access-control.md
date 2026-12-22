# A01:2025 Broken Access Control

[Back to the index](README.md) | [OWASP reference](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/)

## What it is

The application lets a user do something they should not be allowed to do, because the check
happens in the wrong place or not at all. The classic cases:

- **IDOR** (insecure direct object reference): the URL or API call carries an id, and the server
  returns the object for that id without checking that it belongs to the caller.
- **Missing function-level checks**: an admin page that is only hidden in the menu, not protected on
  the server.
- **Forced browsing**: guessing a path that was never linked.
- **Privilege escalation**: changing a role or an owner field in a request body and having the
  server accept it.

It is the number one category because it is both common and directly damaging: other people's data,
other people's actions.

## Where to practise it

- **Juice Shop**: the basket API. Log in as one user, then request another user's basket id. Also
  the administration section, which is reachable if you find the route even though the link is
  hidden.
- **DVWA**: less useful for this one. It is mostly a server-rendered app with a single user.

## Exercise

1. Start the lab: `docker compose up -d`, open http://localhost:3000.
2. Register two accounts, A and B. As B, add something to the basket so B has a basket with items.
3. As A, open DevTools, Network tab, and note the request that loads your own basket:
   `GET /rest/basket/<id>`.
4. Change the id to B's basket id and send it with A's session.
5. Record the status code and whether the response contains B's items.
6. Now try the same idea on the administration section: find the route, request it as a normal
   user, and see whether the UI or the server is doing the protecting.
7. Write down which layer made the decision. That is the whole lesson.

## What the fix looks like

- Authorise on the server for every object, using the authenticated identity, not the id in the
  request: `SELECT ... WHERE id = ? AND owner_id = ?`.
- Deny by default: a route that has no explicit permission is closed.
- Return 404 for objects the caller cannot see, so the API does not confirm the id exists.
- Do not rely on hiding UI. Hidden is not protected.
- Add a test per endpoint that requests another user's object and expects a refusal.

## What I actually did

Not run yet. When I do, this section gets the request, the response, a screenshot, and the line of
server code that should have said no.
