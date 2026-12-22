# A07:2025 Authentication Failures

[Back to the index](README.md) | [OWASP reference](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/)

## What it is

The application cannot reliably tell who someone is, or lets an attacker become someone else.
Weak password rules, no limit on login attempts, credentials in the URL, session ids that survive
logout, password reset flows that leak whether an account exists, no second factor on anything that
matters.

## Where to practise it

- **DVWA**: the Brute Force module, which has no lockout at the low level. It is the cleanest
  demonstration of what "no rate limit" means.
- **Juice Shop**: the login flow, the security questions, and the reset path.

## Exercise

1. Start the lab and open DVWA, security level low, Brute Force module.
2. Send a wrong password a few times and watch the response. Note that nothing changes: no lockout,
   no delay, no captcha.
3. With Burp Suite Community or a short script against `localhost`, try a small wordlist. Stay
   inside the lab. Record how many attempts per second the app accepted.
4. Look at what the failed response reveals: does it say "wrong user" and "wrong password"
   differently? That is user enumeration.
5. In Juice Shop, look at the account recovery questions and think about who could answer them.
6. Log out and replay the old session cookie. Does it still work?

## What the fix looks like

- Rate limit and lock out by account and by IP, with backoff, and log every failure.
- Strong password policy, checked against known-breached lists, not just complexity rules.
- Second factor for anything sensitive, and step-up authentication for high risk actions.
- Identical responses for wrong user and wrong password, and identical timing.
- Rotate the session on login, invalidate it on logout, and expire it.
- Reset tokens: random, single use, short lived, and never revealing whether the account exists.

## What I actually did

Not run yet. This section will hold the attempt rate observed, the responses compared, and the
cookie replay result.
