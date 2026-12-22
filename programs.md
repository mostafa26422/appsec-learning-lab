# Programmes that pay, verified

Every programme below was checked on **22 December 2026** on its own policy page, not on a
directory or an aggregator. Programmes change without notice: re-read the policy before you test
anything, and treat the policy page as the only permission that exists, valid only inside the scope
it names.

If a programme is not on this page, that means I have not verified it. It does not mean it is
closed, and it certainly does not mean it is open to me.

## Read this before the table

- **Own account, own identity.** Every submission has to come from an account registered to me, in
  my own name, with my own ID for verification. Testing in someone else's name, or from someone
  else's account, is a policy violation and, if the testing was unauthorised, a crime.
- **Testing outside a programme is a crime.** Unauthorised access is an offence under Egypt's
  Anti-Cyber and Information Technology Crimes Law (Law No. 175 of 2018) and equivalent laws
  elsewhere. A programme's safe harbour only covers work that follows its policy exactly.
- **VDP means unpaid.** A Vulnerability Disclosure Programme takes reports and fixes things, but
  pays nothing. That is not a reason to skip it: a VDP is real practice with real triage, and it
  needs no identity verification on the big platforms.
- **KYC is the wall between "can report" and "can be paid".** As of today: HackerOne requires
  identity verification before submitting to any bug bounty programme, and VDPs are exempt.
  Bugcrowd requires identity verification before submitting to managed bug bounty programmes.
  Intigriti verifies identity through Onfido, and YesWeHack runs KYC through its payment provider
  MangoPay, before a payout. So the sensible order is VDPs first, KYC when a paid report is real.

## Realistic starting points

Sorted for a beginner in Cairo: published policy, a scope a single person can read in one sitting,
a report route that does not need an invitation, and no long queue of researchers who have already
found everything.

| Programme | Country | Type | Rewards | How to report | Scope | Official URL |
| --- | --- | --- | --- | --- | --- | --- |
| Rabbit (RabbitMart) | Egypt | Bug bounty | Yes. Critical 1,500 to 2,500 USD, high 750 to 1,000, medium 150 to 300, low 50 to 100, by CVSS 3.1, paid in EGP | Email security@rabbitmart.com, with `X-Bug-Bounty: <handle>` on every request and at most 5 requests per second | `*.rabbitmart.com`, `api-prod.rabbitmart.com`, the customer app, checkout, cart, coupons, wallet, and cloud issues reachable from those | https://www.rabbitmart.com/security/ |
| Jumia (including Jumia Egypt) | Egypt, group-wide | VDP | No, recognition only (hall of fame) | Email security@jumia.com, GPG key published | `*.jumia.*` and the Jumia iOS and Android apps | https://group.jumia.com/security/ |
| Noon (including noon Egypt) | UAE and Egypt | Responsible disclosure, rewards possible | No published range; the policy says issues are "generally not eligible for rewards" unless they affect sensitive subdomains or customer data, so assume unpaid unless they say otherwise | Email appsec@noon.com | `.noon.com` and `.sivvi.com`, excluding third-party subdomains | https://www.noon.com/egypt-en/security/ |
| Careem | UAE, operates in Egypt | VDP | No rewards published | Through https://security.careem.com/ | `*.careem.com`, `*.careem-engineering.com`, `*.careem-internal.com`, and the Careem, Careem NOW, Captain and BUS apps on Android and iOS | https://security.careem.com/guidelines |
| Alshaya Group | Kuwait, brands across the Gulf and Egypt | VDP | No rewards published | Through HackerOne, https://hackerone.com/alshaya | Open scope: accepts reports for all owned assets based on impact, even if not listed | https://www.alshaya.com/en/vdp/ |
| Emirates Group | UAE | VDP | No rewards published | Email security@emirates.com, PGP key published | `*.emirates.com`, `*.dnata.com`, `*.emiratesflightcatering.com`, `*.elr.ae`, `*mmidubai.com`, `*.air-dispatch.com` | https://hackerone.com/emirates |

Published response targets, because they tell you whether a programme actually triages: Rabbit
acknowledges in 2 business days, triages in 5, decides on a reward within 30 days of validation.
Alshaya targets 1 business day for a first response and 3 to 5 days to triage. Careem commits to
responding to valid reports within 7 business days. Noon and Jumia publish no targets.

## Paid, but not confirmed open to new researchers

| Programme | Country | What it publishes | Why it is not in the list above |
| --- | --- | --- | --- |
| Vodafone Oman | Oman | HackerOne bounty policy with ranges: 300 to 500 USD low, 1,000 to 1,500 medium, 3,000 to 5,000 high, 6,000 to 10,000 critical, average critical bounty 9,000 USD | Its own disclosure policy describes it as a private programme, so I could not confirm that a new researcher can join. Do not count on it. https://hackerone.com/vodafone_oman |

## Checked and deliberately left out

These are the traps. A directory entry is not a programme.

- **Vodafone Egypt** (hackerone.com/vodafone_egypt), **CIB Egypt** (hackerone.com/cibegypt),
  **Emaar Properties** (hackerone.com/emaardubai) and **Arab National Bank** (hackerone.com/arabnationalbank):
  all four have HackerOne pages that say "There are no known guidelines for reporting potential
  security vulnerabilities to this organization." There is no published policy, no scope and no
  permission. Do not test them.
- **DragonMeta and Cybertron**: the Egyptian platforms. Still no public site I can verify. dmeta.me
  is a parked domain listed for sale, and no cybertron domain resolves to anything but a for-sale
  page. They exist and post on LinkedIn, but there is nothing to point a reader at. Recheck before
  relying on either.
- **Luciq** (formerly Instabug, founded in Cairo): publishes a security.txt with
  security@luciq.ai, but I could not find a published policy page, so it is a contact address, not
  a programme.

## The global platforms

These are not programmes. They are where the programmes are listed, and where a report gets
triaged and paid.

| Platform | URL | KYC | What to use it for |
| --- | --- | --- | --- |
| HackerOne | https://hackerone.com/bug-bounty-programs | ID verification required before submitting to any bug bounty programme; VDPs are exempt | The largest directory. Filter for public programmes, start with the VDPs. |
| Bugcrowd | https://bugcrowd.com/programs | Identity verification required before submitting to managed bug bounty programmes, through Jumio | Public programmes and VDPs, with clearer triage feedback than most. |
| Intigriti | https://www.intigriti.com/programs | Identity verification through Onfido before a payout | Public programmes, mostly European, less crowded for the same bug class. |
| YesWeHack | https://yeswehack.com/programs | KYC through MangoPay before a payout | Strong French and European programmes, and a good VDP list. |

## How to pick your first target

- **Small and fresh beats big and picked-over.** A programme that launched last month with three
  domains is worth more than a giant where every endpoint has been tested for years.
- **Look for recently added assets.** A new app, a new domain, an acquisition. Nobody has looked at
  those yet.
- **Prefer programmes that publish response targets.** If they commit to triaging in 5 days, they
  will read the report.
- **Read the out-of-scope and non-qualifying list first.** It is the cheapest five minutes in this
  whole process and it prevents most rejections.
- **Stay in the classes I am learning**: access control, misconfiguration, exposed endpoints, IDOR.
  They are found by hand, they pay, and they are exactly what the exercises in this repo drill.
- **One programme at a time.** Finish the report before opening another tab.

## How to report

- **Email programmes** (Rabbit, Jumia, Noon, Emirates): plain text, subject line that names the
  asset and the impact, numbered reproduction steps, the request and response, the impact, the
  fix. No giant attachments, no other people's data, no screenshots of a customer record you did
  not need to open.
- **Platform programmes** (Alshaya, Vodafone Oman, and anything found through HackerOne, Bugcrowd,
  Intigriti or YesWeHack): complete the profile and the payout and tax details first, then submit
  through the platform so the report is timestamped and triaged in public.
- **Always** say what you accessed and confirm that you deleted it, and never publish before a fix
  and an agreed date.

Back to [the money route](bounty.md) and [the index](README.md).
