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
- **KYC is the wall between "can report" and "can be paid".** HackerOne requires identity
  verification before submitting to any bug bounty programme, and VDPs are exempt. Bugcrowd requires
  identity verification before submitting to managed bug bounty programmes. Intigriti verifies
  identity through Onfido, and YesWeHack runs KYC through its payment provider MangoPay, before a
  payout. So the sensible order is VDPs first, KYC when a paid report is real.

## Realistic starting points

Sorted for a beginner in Cairo: a published policy, a scope one person can read in a sitting, a
report route that does not need an invitation, and no queue of researchers who have already found
everything.

| Programme | Country | Type | Rewards | Policy page |
| --- | --- | --- | --- | --- |
| Rabbit (RabbitMart) | Egypt | Bug bounty | Yes, 50 to 2,500 USD by severity | https://www.rabbitmart.com/security/ |
| Jumia (incl. Jumia Egypt) | Egypt, group-wide | VDP | No, recognition only | https://group.jumia.com/security/ |
| Noon (incl. noon Egypt) | UAE, Egypt | Disclosure, rewards possible | No published range | https://www.noon.com/egypt-en/security/ |
| Careem | UAE, Egypt | VDP | No rewards published | https://security.careem.com/guidelines |
| Alshaya Group | Kuwait, Gulf, Egypt | VDP | No rewards published | https://www.alshaya.com/en/vdp/ |
| Emirates Group | UAE | VDP | No rewards published | https://hackerone.com/emirates |

### Rabbit (RabbitMart), Egypt

- **Rewards:** critical 1,500 to 2,500 USD, high 750 to 1,000, medium 150 to 300, low 50 to 100, set
  by CVSS 3.1 and paid in EGP.
- **How to report:** email security@rabbitmart.com, in English or Arabic, with
  `X-Bug-Bounty: <handle>` on every request and at most 5 requests per second.
- **Scope:** `*.rabbitmart.com`, `api-prod.rabbitmart.com`, the customer app, checkout, cart,
  coupons, wallet, and cloud issues reachable from those. Staging, payment providers, corporate
  networks, port scanning, phishing and DoS are out.
- **Response targets:** acknowledged in 2 business days, triaged in 5, reward decision within 30
  days of validation. Safe harbour is stated for research that follows the policy.

### Jumia (including Jumia Egypt)

- **Rewards:** none, recognition in their hall of fame.
- **How to report:** email security@jumia.com, GPG key published on the page.
- **Scope:** `*.jumia.*` and the Jumia iOS and Android apps.
- **Good first target because** the scope is wide, the route is a plain email, and there is no
  identity verification to clear.

### Noon (including noon Egypt)

- **Rewards:** no published range. The policy says issues are "generally not eligible for rewards"
  unless they affect sensitive subdomains or customer data, so assume unpaid unless they say
  otherwise.
- **How to report:** email appsec@noon.com with location, impact, reproduction steps and a fix.
- **Scope:** `.noon.com` and `.sivvi.com`, excluding third-party subdomains.

### Careem

- **Rewards:** none published.
- **How to report:** through https://security.careem.com/, following the programme terms.
- **Scope:** `*.careem.com`, `*.careem-engineering.com`, `*.careem-internal.com`, and the Careem,
  Careem NOW, Captain and BUS apps on Android and iOS.
- **Response:** they commit to responding to valid reports within 7 business days. Video-only
  proofs of concept are not accepted.

### Alshaya Group

- **Rewards:** none published.
- **How to report:** through HackerOne, https://hackerone.com/alshaya. Managed by HackerOne.
- **Scope:** open scope. They accept reports for all owned assets based on impact, even when the
  asset is not listed.
- **Response:** 1 business day for a first response, 3 to 5 days to triage.

### Emirates Group

- **Rewards:** none published.
- **How to report:** email security@emirates.com, PGP key published.
- **Scope:** `*.emirates.com`, `*.dnata.com`, `*.emiratesflightcatering.com`, `*.elr.ae`,
  `*mmidubai.com`, `*.air-dispatch.com`.

## Paid, but not confirmed open to new researchers

**Vodafone Oman** publishes a HackerOne bounty policy with real ranges: 300 to 500 USD for low,
1,000 to 1,500 medium, 3,000 to 5,000 high, 6,000 to 10,000 critical, with an average critical
bounty of 9,000 USD. Its own disclosure policy describes it as a private programme, so I could not
confirm that a new researcher can join. Do not count on it.
https://hackerone.com/vodafone_oman

## Checked and deliberately left out

These are the traps. A directory entry is not a programme.

- **Vodafone Egypt** (hackerone.com/vodafone_egypt), **CIB Egypt** (hackerone.com/cibegypt),
  **Emaar Properties** (hackerone.com/emaardubai) and **Arab National Bank**
  (hackerone.com/arabnationalbank) all have HackerOne pages that say "There are no known guidelines
  for reporting potential security vulnerabilities to this organization." No published policy, no
  scope, no permission. Do not test them.
- **DragonMeta and Cybertron**, the Egyptian platforms: still no public site I can verify. dmeta.me
  is a parked domain listed for sale, and no cybertron domain resolves to anything but a for-sale
  page. They exist and post on LinkedIn, but there is nothing to point a reader at.
- **Luciq** (formerly Instabug, founded in Cairo): publishes a security.txt with
  security@luciq.ai, but I could not find a published policy page, so it is a contact address, not a
  programme.

## The global platforms

These are not programmes. They are where programmes are listed, and where a report gets triaged and
paid.

- **HackerOne**, https://hackerone.com/bug-bounty-programs . Identity verification required before
  submitting to any bug bounty programme, VDPs exempt. The largest directory.
- **Bugcrowd**, https://bugcrowd.com/programs . Identity verification required before submitting to
  managed bug bounty programmes, through Jumio. Public programmes and VDPs.
- **Intigriti**, https://www.intigriti.com/programs . Identity verification through Onfido before a
  payout. Mostly European public programmes, less crowded for the same bug class.
- **YesWeHack**, https://yeswehack.com/programs . KYC through MangoPay before a payout. Strong
  French and European programmes, and a good VDP list.

## How to pick your first target

- **Small and fresh beats big and picked-over.** A programme that launched last month with three
  domains is worth more than a giant where every endpoint has been tested for years.
- **Look for recently added assets.** A new app, a new domain, an acquisition. Nobody has looked at
  those yet.
- **Prefer programmes that publish response targets.** If they commit to triaging in 5 days, they
  will read the report.
- **Read the out-of-scope and non-qualifying list first.** It is the cheapest five minutes in this
  process and it prevents most rejections.
- **Stay in the classes I am learning:** access control, misconfiguration, exposed endpoints, IDOR.
  They are found by hand, they pay, and they are exactly what the exercises in this repo drill.
- **One programme at a time.** Finish the report before opening another tab.

## How to report

- **Email programmes** (Rabbit, Jumia, Noon, Emirates): plain text, a subject line naming the asset
  and the impact, numbered reproduction steps, the request and response, the impact, the fix. No
  giant attachments, no other people's data, no screenshot of a customer record I did not need to
  open.
- **Platform programmes** (Alshaya, and anything found through the four platforms): complete the
  profile and the payout and tax details first, then submit through the platform so the report is
  timestamped and triaged in public.
- **Always:** say what I accessed, confirm I deleted it, and never publish before a fix and an
  agreed date.

Back to [the money route](bounty.md) and [the index](README.md).
