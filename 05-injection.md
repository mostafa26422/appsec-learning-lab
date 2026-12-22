# A05:2025 Injection

[Back to the index](README.md) | [OWASP reference](https://owasp.org/Top10/2025/A05_2025-Injection/)

## What it is

Untrusted input is interpreted as code or as a query instead of as data. SQL injection is the
famous one, but the same failure shows up in command injection, LDAP, template injection, header
injection, and cross-site scripting, where the "interpreter" is the browser.

The tell is always the same: a string is concatenated into something that has syntax.

## Where to practise it

- **DVWA**: the SQL Injection module (low) is a single input concatenated into a query. The Command
  Injection module is the same mistake with a shell on the other end.
- **Juice Shop**: the login form accepts a SQL payload that bypasses authentication, and the search
  and review fields are good places to look at input handling.

## Exercise

1. Start the lab, open DVWA, security level low, SQL Injection module.
2. Enter a normal id, for example `1`, and note the query result.
3. Enter `1' OR '1'='1` and observe that the result set changes. That is the whole bug: the quote
   ended the string and the rest became SQL.
4. Try `1' UNION SELECT user, password FROM users-- -` and see whether you can read the users table.
   Only in the local lab, and only to understand the mechanics.
5. Move to the Command Injection module and repeat the idea with a shell command.
6. In Juice Shop, try the login bypass with `' OR 1=1--` in the email field.
7. For each one, write the line of code that would have prevented it.

## What the fix looks like

- **Parameterised queries** or an ORM that binds values. The query text is fixed, the input is data.
- **Never build a shell command from input.** Use an API, or an allowlist of arguments.
- **Encode output** for its context (HTML, attribute, JavaScript, URL) and add a Content Security
  Policy for defence in depth.
- **Validate input** against what is expected: type, length, format. Validation is a filter, not the
  fix.
- Least privilege on the database account, so a successful injection cannot read everything.

## What I actually did

Not run yet. This section will hold the payload, the response, and the fixed query.
