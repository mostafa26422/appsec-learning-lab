# A09:2025 Security Logging and Alerting Failures

[Back to the index](README.md) | [OWASP reference](https://owasp.org/Top10/2025/A09_2025-Security_Logging_and_Alerting_Failures/)

## What it is

The attack happened, and nobody knows. Logins that are not logged, failures that are not counted,
logs that nobody reads, alerts that nobody configured, and the opposite problem too: passwords and
tokens written into log files in plain text.

Without logging and alerting, every other category becomes invisible in production. Detection is
the difference between an incident and a quiet breach.

## Where to practise it

- **The lab itself**: both containers write logs. Reading them is the exercise.
- **DVWA**: a brute force run leaves a trail in the web server log, if the log is configured to keep
  it.

## Exercise

1. Start the lab, then run a few failed logins against DVWA.
2. Read the container log: `docker compose logs dvwa`, and look inside the container for the Apache
   access and error logs if they are not on stdout.
3. Find your own failed attempts. Write down what the log records: time, source, path, status, user
   agent. Note what it does not record.
4. Now try the same against Juice Shop: `docker compose logs juice-shop`. Compare what each app
   gives you.
5. Write three detection rules you would want in production: repeated failed logins from one
   source, a burst of 403s from one session, an admin route requested by a non-admin account.
6. Check the logs for anything that should not be there: tokens, passwords, personal data.

## What the fix looks like

- Log authentication events, authorisation failures, and changes to sensitive data, with who, what,
  when and from where.
- Alert on patterns, not on single events, and route the alert to a person.
- Keep logs out of reach of the application account, and retain them long enough to investigate.
- Never log secrets, tokens, passwords or full personal records.
- Make the logs structured, so rules can be written and tested.

## What I actually did

Not run yet. This section will hold the log lines from my own failed attempts and the three rules I
wrote.
