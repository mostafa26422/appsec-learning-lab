# A02:2025 Security Misconfiguration

[Back to the index](README.md) | [OWASP reference](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/)

## What it is

The code is fine but the deployment is not. Default accounts, debug mode left on, verbose errors,
directory listing, unused features and sample apps still installed, missing security headers,
permissive CORS, cloud storage left open.

It is the category where the fix is usually configuration, not programming, which makes it the
cheapest kind of bug to find and the cheapest to fix. That is also why it is a good place to start
bounty hunting.

## Where to practise it

- **DVWA**: the app ships with `admin` / `password`, and it has a `phpinfo()` page that leaks paths,
  versions and configuration. Both are the bug, not a convenience.
- **Juice Shop**: error responses, exposed files, and the settings that make some challenges
  possible at all.

## Exercise

1. Start the lab and open http://localhost:8080.
2. Log in with the default credentials without changing anything. Note that the app never forced a
   password change.
3. Find the `phpinfo()` page and read what it tells you: PHP version, document root, loaded modules,
   environment variables. Write down which of those would help an attacker.
4. In DevTools, look at the response headers of the DVWA and Juice Shop home pages. List which of
   these are missing: `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options` or
   `frame-ancestors`, `Strict-Transport-Security`, `Referrer-Policy`.
5. In Juice Shop, provoke an error and read what the response gives away. Paths, versions, stack
   traces and framework names all count.
6. Write the smallest set of configuration changes that would have prevented each finding.

## What the fix looks like

- No default credentials anywhere; force a change on first login, and never ship a demo account.
- Debug and diagnostic pages off in anything reachable, including "internal" tools.
- Generic error pages to users, detailed errors to the server log only.
- Security headers set at the edge or the framework, not per page.
- Remove what is not used: sample apps, old endpoints, unused modules, directory listing.
- Configuration in code, reviewed, so it cannot drift silently.

## What I actually did

Not run yet. This section will list the exact headers observed, the exposed paths found, and the
config diff that closes them.
