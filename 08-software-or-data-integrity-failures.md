# A08:2025 Software or Data Integrity Failures

[Back to the index](README.md) | [OWASP reference](https://owasp.org/Top10/2025/A08_2025-Software_or_Data_Integrity_Failures/)

## What it is

The application trusts data or code without checking that it is intact and came from where it says.
Unsigned updates, deserialising whatever the client sends, a JWT whose signature is never verified,
a CI pipeline that will deploy any artefact pushed to it, a package installed from a URL.

The theme is trust: something arrived, and nobody asked whether it should be believed.

## Where to practise it

- **Juice Shop**: the JSON Web Tokens. Decode one, look at the algorithm, and see what happens when
  the payload is changed. Several challenges live here.
- **DVWA**: not the place for this one.

## Exercise

1. Start the lab, log in to Juice Shop, and find the token the app stores (local storage or a
   cookie).
2. Decode the three parts with base64. Read the header and the payload. Note the algorithm.
3. Change a value in the payload (a role, an id, a discount) and re-send the token unchanged
   otherwise. Observe whether the server rejects it.
4. Try the classic `alg: none` case. If the server accepts an unsigned token, that is the whole bug.
5. Look at the coupon flow: can a coupon token be forged or replayed?
6. Write down what verification the server should have done before trusting any of it.

## What the fix looks like

- Verify signatures with a fixed algorithm allowlist, and reject `none`.
- Never trust claims for authorisation that the client can set; look the user up server side.
- Sign artefacts and verify before deploying; pin what your pipeline runs.
- Do not deserialise untrusted input into objects. Parse into a strict schema.
- Use integrity checks (hashes, signatures) for anything downloaded at runtime.

## What I actually did

Not run yet. This section will hold the decoded token, the modified claim, and the server's answer.
