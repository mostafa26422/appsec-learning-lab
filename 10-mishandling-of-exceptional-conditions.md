# A10:2025 Mishandling of Exceptional Conditions

[Back to the index](README.md) | [OWASP reference](https://owasp.org/Top10/2025/A10_2025-Mishandling_of_Exceptional_Conditions/)

## What it is

New in the 2025 list. The application does the wrong thing when something goes wrong: it fails open
instead of closed, it leaks a stack trace, it crashes on malformed input, it treats a missing value
as "allowed", or it swallows an exception and carries on with half the checks done.

Error handling is security code. The unhappy path is where the guards get skipped.

## Where to practise it

- **Juice Shop**: the APIs. Send malformed JSON, a wrong type, an empty body, or an unexpected
  field, and read what comes back.
- **DVWA**: the file inclusion modules show what happens when a path cannot be resolved and the
  error is the only boundary.

## Exercise

1. Start the lab and open Juice Shop. Pick one API endpoint you have already seen in DevTools.
2. Send the same request with a malformed body: truncated JSON, a string where a number belongs, a
   missing required field.
3. Record the status code and the body. Does it return a stack trace, a framework name, a file path
   or a database error?
4. Try an oversized value and an unexpected type. Note anything that takes longer than it should,
   which suggests unhandled work.
5. Look for a case where the error path skips a check: for example a missing field that ends up as
   `null` and is treated as authorised.
6. Write the handling you would want: fail closed, log the detail server side, return a generic
   error to the client.

## What the fix looks like

- Fail closed. If an authorisation check throws, the answer is no.
- One central error handler that returns a generic message and a correlation id, and logs the detail
  where only operators can read it.
- Validate input before it reaches logic, and reject unknown fields.
- Never let an exception skip a security control; wrap the whole path, not just the happy part.
- Test the error paths deliberately, including timeouts and partial failures.

## What I actually did

Not run yet. This section will hold the malformed request, the error returned, and what it revealed.
