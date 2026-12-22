# A04:2025 Cryptographic Failures

[Back to the index](README.md) | [OWASP reference](https://owasp.org/Top10/2025/A04_2025-Cryptographic_Failures/)

## What it is

Data that should be secret is not, because the cryptography is missing, weak or misapplied.
Passwords hashed with MD5, sessions that are guessable, secrets committed in a repository, HTTP
instead of HTTPS, home-made encryption, keys stored next to the data they protect.

The mistake is usually not the algorithm. It is using a fast hash for passwords, using randomness
that is not random, or not encrypting at all.

## Where to practise it

- **DVWA**: the Weak Session IDs module shows how a session identifier can be predictable. The
  Insecure CAPTCHA module is another example of a security decision made in the wrong place.
- **Juice Shop**: password reset flows built on weak knowledge, and secrets that should not be in
  the client at all.

## Exercise

1. Start the lab, open DVWA, set security to low, and open the Weak Session IDs module.
2. Click "Generate" a few times and record the cookie values. Work out the pattern. If you can
   predict the next one, so can an attacker.
3. Take a password from the lab database and look at how it is stored. Note the hash type and
   whether it is salted. If it is a fast hash, estimate how long a wordlist would take against it.
4. Search my own projects for anything that looks like a key, a token or a password in a committed
   file. Then check whether that file is in the history even if it was removed later.
5. Write down what the correct construction would be for each case: password storage, session
   identifiers, secrets in configuration.

## What the fix looks like

- Passwords: Argon2id, scrypt or bcrypt with a sensible cost, never MD5 or SHA-1 or plain SHA-256.
- Session identifiers: generated with a cryptographically secure random generator, long enough, and
  rotated on login.
- Transport: TLS everywhere, HSTS, no mixed content.
- Secrets: environment or a secret manager, never in the repository, and rotate anything that was
  ever committed.
- Do not invent encryption. Use the library primitives as documented.

## What I actually did

Not run yet. This section will show the session values I collected, the pattern I found, and the
hash I identified.
