# AppSec learning lab

Learning application security in public: the OWASP Top 10, one category at a time, each with a
hands-on exercise against a deliberately vulnerable app running on my own machine.

I am a project manager in Cairo who runs medical conferences. I am not a penetration tester and I
have no security track record. This repository is the record of me learning, honestly, including
the parts I have not done yet. Every exercise below is unchecked until I have actually run it and
written up what happened.

Started December 2026.

---

## Read this first: scope and permission

**Only test systems you own or have explicit written permission to test.**

- Everything in this repository is designed to run against **local practice targets**: OWASP Juice
  Shop and DVWA, started on your own computer with the compose file in this repo.
- Nothing here is an instruction to test a real website. Running these techniques against a system
  you do not own or have written permission for is a criminal offence in Egypt and in most other
  countries, and it is not what this repo is for.
- The lab containers are bound to `127.0.0.1` on purpose, so they are not reachable from your
  network or the internet.
- If you ever find a real vulnerability by accident, do not exploit it. Stop, keep the evidence,
  and report it to the owner or to a programme that covers the asset.

The long version is in [SCOPE.md](SCOPE.md).

## The lab

Two deliberately insecure applications, both well known, both free:

| App | What it is good for | Runs at |
| --- | --- | --- |
| [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) | Modern single-page app, broad coverage, built-in scoreboard | http://localhost:3000 |
| [DVWA](https://github.com/digininja/DVWA) | Classic server-rendered PHP app, one module per vulnerability class | http://localhost:8080 |

```bash
docker compose up -d
```

Juice Shop: open http://localhost:3000 and find the scoreboard under the hamburger menu, or go
straight to `/#/score-board`. Challenges are marked solved as you go, which makes progress easy to
record.

DVWA: open http://localhost:8080, log in with `admin` / `password`, click **Create / Reset
Database**, then set **DVWA Security** to `low`. Raise it to `medium` and `high` later, once the low
level is boring.

Stop everything with `docker compose down`. Both containers bind to localhost only.

## Roadmap

The list is the [OWASP Top 10:2025](https://owasp.org/Top10/), the current released version. Each
row links to my notes for that category: what it is, where to practise it, the exercise, what the
fix looks like, and a section I fill in only after I have run it.

| # | Category | Practise on | Status |
| --- | --- | --- | --- |
| A01 | [Broken Access Control](01-broken-access-control.md) | Juice Shop, DVWA | Not started |
| A02 | [Security Misconfiguration](02-security-misconfiguration.md) | DVWA, Juice Shop | Not started |
| A03 | [Software Supply Chain Failures](03-software-supply-chain-failures.md) | any small project of mine | Not started |
| A04 | [Cryptographic Failures](04-cryptographic-failures.md) | DVWA, Juice Shop | Not started |
| A05 | [Injection](05-injection.md) | DVWA, Juice Shop | Not started |
| A06 | [Insecure Design](06-insecure-design.md) | Juice Shop | Not started |
| A07 | [Authentication Failures](07-authentication-failures.md) | DVWA, Juice Shop | Not started |
| A08 | [Software or Data Integrity Failures](08-software-or-data-integrity-failures.md) | Juice Shop | Not started |
| A09 | [Security Logging and Alerting Failures](09-security-logging-and-alerting-failures.md) | the lab's own logs | Not started |
| A10 | [Mishandling of Exceptional Conditions](10-mishandling-of-exceptional-conditions.md) | Juice Shop | Not started |

Status values I use: `Not started`, `In progress`, `Done`, `Revisit`. [progress.md](progress.md)
holds the running log and the dates.

## How each topic is written up

Every topic file has the same shape, so the repo stays readable as it grows:

1. **What it is** in plain language, plus the OWASP link.
2. **Where to practise it**, with the exact module or challenge.
3. **The exercise**, numbered steps someone else could follow.
4. **What the fix looks like**, in code or configuration terms.
5. **What I actually did**. This is the only section that is evidence. It stays empty until I have
   done the work, and then it holds the request and response I saw, what I concluded, and what
   would have stopped me.

An empty section is not a gap in the writing. It is the honest state of the work.

## Where the material comes from

- [OWASP Top 10:2025](https://owasp.org/Top10/) for the categories and their definitions.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) and [DVWA](https://github.com/digininja/DVWA)
  for the practice targets.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) for free guided labs when
  a topic needs more than the two apps above give.

## Turning this into income

There is a real route from this repo to paid work: bug bounty programmes. It is slow, it is
competitive, and it takes months of practice before anything pays. I have written down what I
actually know about it in [bounty.md](bounty.md), and the programmes I have verified as open today
are in [programs.md](programs.md), with their scope, rewards and reporting routes. No promises, and
no claims about earnings.
