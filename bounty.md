# The money route: bug bounty

Bug bounty is the honest way to turn this learning into income: companies publish a scope, invite
researchers to test inside it, and pay for valid reports. It is also slow. Most people spend months
learning before their first valid report, and most reports on big public programmes are duplicates
of something already reported.

I am writing this down as the plan, not as a result. **I have not submitted a report yet and this
repo promises no income.** What it gives me is the training ground: the same classes of bug, in
order, with write-ups, so that when I do open a programme I know what I am looking at.

## Where it pays today

### Egypt

| Programme | Type | How to reach it | Notes |
| --- | --- | --- | --- |
| Rabbit (RabbitMart) | Company-run programme, self-hosted | https://www.rabbitmart.com/security/ , reports to security@rabbitmart.com | Published policy, version 1.0, effective November 2026. Rewards in USD, paid in EGP. Details below. |
| DragonMeta | Platform, Cairo | LinkedIn: company/dragonmeta | Egypt's first bug bounty platform, founded 2023, Cairo. Runs company programmes and onboards researchers through its LinkedIn presence. I could not verify a public sign-up site in December 2026, so check the current one before relying on it. |
| Cybertron | Platform, Egypt | LinkedIn: company/cybertroneg | Egyptian bug bounty and vulnerability management platform. Same caveat: no public site I could verify, so confirm before spending time. |

Rabbit is the most useful one for me right now, because everything is published and specific:

- **Scope**: `*.rabbitmart.com`, `api-prod.rabbitmart.com`, the Rabbit customer app, checkout, cart,
  coupons and wallet, and cloud weaknesses reachable from those. Staging, payment providers,
  corporate networks, port scanning, phishing and DoS are explicitly out of scope.
- **Rewards**: Critical (CVSS 9.0 to 10.0) 1,500 to 2,500 USD. High 750 to 1,000. Medium 150 to 300.
  Low 50 to 100. Severity is theirs to decide, and a report without clear reproduction steps is not
  eligible.
- **Rules**: identify traffic with an `X-Bug-Bounty: <handle>` header, stay at or below 5 requests
  per second, do not complete real orders or contact riders or customers, delete anything accessed
  once the report is sent.
- **Response targets**: acknowledged in 2 business days, triaged in 5, reward decision within 30
  days of validation. Business days are Sunday to Thursday, Cairo time.
- **Safe harbour**: they state that research following the policy is authorised and that they will
  not pursue action under Egypt's Law No. 175 of 2018. That protection depends on following the
  policy exactly.

### Global

| Platform | URL | Why it is useful |
| --- | --- | --- |
| HackerOne | https://www.hackerone.com/ | The largest set of public programmes. Many have no bounty but still triage and give reputation, which is how a first report gets accepted. |
| Bugcrowd | https://www.bugcrowd.com/ | Similar. Good for public programmes with clear scopes and for Vulnerability Disclosure Programmes (VDPs), which are unpaid but real. |
| Intigriti | https://www.intigriti.com/ | Strong European programmes, generally less crowded than HackerOne for the same bug class. |

Start with **public** programmes and VDPs. Private invitations come later, usually after a few
accepted reports.

## How to enter

1. **Pick one programme and read the whole policy.** Scope, out of scope, testing rules, reward
   table, disclosure rules. Most rejections are scope mistakes, not bad bugs.
2. **Create the account and complete the profile.** Real name or a consistent handle, a payout
   method, and the tax details the platform asks for. Do this before hunting, not after a finding.
3. **Reconnaissance inside the scope only.** Read the app as a normal user. Note the endpoints,
   the parameters, the roles, the objects with IDs. No scanners against production.
4. **Start with the boring classes.** Misconfiguration, exposed endpoints, access control and IDOR
   pay, and they are the classes this repo drills. Exotic bug chains come later.
5. **Reproduce it twice, cleanly.** Once to find it, once following your own written steps, with
   the requests captured.
6. **Write the report and submit.** Then stop testing that asset until they reply.

## Why the boring classes first

- **Access control and IDOR** (A01) are everywhere and are usually a manual find: change an ID,
  change a role, see what the server forgets to check. No tool required.
- **Security misconfiguration** (A02) is common: an exposed admin panel, a debug endpoint, a
  directory listing, default credentials on an internal tool that is public.
- Both are **fast to demonstrate**, which matters when a triager has forty reports in the queue.
- Both are exactly what I practise in [01](01-broken-access-control.md) and
  [02](02-security-misconfiguration.md), so the training and the earning point the same way.

## A report that gets paid

The triager has to be able to reproduce it without asking a question. Every report has the same
seven parts:

1. **Title**: asset plus impact, for example "IDOR in order API exposes any customer's delivery
   address".
2. **Affected asset**: the exact URL, endpoint or app version.
3. **Summary**: two or three sentences. What it is, who is affected, what an attacker gets.
4. **Steps to reproduce**: numbered, from a fresh session, with the requests and responses.
5. **Impact**: what this actually lets someone do, in business terms. Money, personal data, account
   takeover, or nothing much.
6. **Evidence**: the request and response, a screenshot or a short screen recording. Redact other
   people's data.
7. **Suggested fix**: one or two sentences. Server-side ownership check, parameterised query,
   remove the endpoint. It shows you understand the bug.

Plus the CVSS v3.1 vector if the programme asks for one.

### Example report (an example, not a real finding)

This is a made-up report against a made-up shop, written to show the shape. It is not a finding
against any real company, and it must not be sent to anyone.

```
Title: IDOR in /api/orders/{id} lets any logged-in user read another customer's order

Asset: https://shop.example.test/api/orders/{id}
Severity: High (CVSS 3.1: AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N)

Summary
The order endpoint returns the full order for any numeric id without checking that the
order belongs to the requesting user. Any account can read any other customer's order,
including name, phone number and delivery address.

Steps to reproduce
1. Create two accounts, A and B, and place one order with each.
2. Log in as A. Open DevTools, Network tab.
3. Request GET /api/orders/<B's order id> with A's session cookie.
4. The response is 200 and contains B's name, phone number and full delivery address.

Request
GET /api/orders/10432 HTTP/1.1
Host: shop.example.test
Cookie: session=<A's session>

Response
HTTP/1.1 200 OK
{"id":10432,"customer":"<B's name>","phone":"<B's phone>","address":"<B's address>"}

Impact
Any registered customer can enumerate order ids and harvest names, phone numbers and home
addresses at scale. That is personal data, and in this shop it also reveals who is buying
what.

Suggested fix
Load the order with a filter on the authenticated user id, or check ownership before
returning it, and return 404 rather than 403 so the endpoint does not confirm that the id
exists. Add a test that requests another user's order and expects 404.
```

## Tracker

Fill this in as I go. One row per submission. Status values: `draft`, `submitted`, `triaged`,
`duplicate`, `informative`, `resolved`, `paid`, `rejected`.

| Date | Programme | Asset | Class | Status | Reward | Report link |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |

Nothing submitted yet.

## Rules that keep me legal and welcome

- **Never test outside the stated scope.** Not a subdomain, not an old version, not a staging box.
- **Never touch data that is not mine.** Use two accounts I created. Prove access with the minimum
  data needed, then stop.
- **Never complete a real transaction, order, booking or message.** No real money, no real riders,
  no real customers.
- **No denial of service, no brute force, no scanning the estate.** Rate limits in the policy are
  hard limits.
- **Stop and report rather than exploit.** If I can read one record, I do not read a thousand.
- **Delete what I accessed**, as most policies require, and say so in the report.
- **Do not publish before a fix** and a date agreed with the programme.
- **Only report from my own accounts**, and never through a proxy that hides who I am.

## Reality check

- The first months usually produce nothing payable. The first goal is one valid, triaged report.
- Duplicates are normal. A duplicate still teaches me what the app already knows.
- Unpaid VDPs are worth doing: they are real practice with real triage feedback.
- The CVSS score is the programme's call, not mine, and the reward is theirs to set.
- This repo is the training ground. The income, if it comes, comes later and slowly.
