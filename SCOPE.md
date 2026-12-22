# Scope: how I practise safely

This file is the rule set for everything in this repository. If a step in a topic file seems to
conflict with it, this file wins.

## 1. What I am allowed to test

- Applications I run myself, on my own machine, from the compose file in this repo.
- Any system where I hold **written** permission from the owner that names the assets, the dates,
  the techniques allowed, and a contact.
- Programmes with a published scope that explicitly covers the asset (see [bounty.md](bounty.md)).

## 2. What I am not allowed to test

- Any website, API, app or network I do not own and have not been given written permission to test,
  including "just a quick look", a login page, or a URL a friend sent me.
- Anything belonging to my employer, my clients, or the venues and suppliers I work with.
- Public IP ranges, shared hosting, or cloud accounts that are not mine.
- Systems in a programme's out-of-scope list. Out of scope means out of scope even if it is
  interesting.

Unauthorised access to a computer system is a criminal offence in Egypt and in most other
countries. "I was only learning" is not a defence, and a permission that was never written down is
not a permission.

## 3. How I keep the lab contained

- Both containers bind to `127.0.0.1`, so they are only reachable from my own machine.
- No port forwarding, no tunnels, no exposing the lab to the internet.
- I do not put real data in the lab. Test accounts and made-up data only.
- I take the lab down when I am finished with a session (`docker compose down`).

## 4. If I find something real by accident

1. Stop testing immediately. Do not try to confirm it, escalate it, or see how far it goes.
2. Keep what I already have: the URL, the time, the request and response, a screenshot.
3. Report it to the owner through their published security contact, or to a programme whose scope
   covers the asset.
4. Do not publish it, do not sell it, and do not tell anyone who is not the owner or the programme.

## 5. If I want to test something outside the lab

I need a written agreement first, covering at minimum:

- the exact assets (domains, IPs, apps, accounts),
- the testing window, with dates and times,
- the techniques allowed and the ones explicitly excluded,
- what to do on finding a critical issue,
- who signs off, with a name and a date.

A chat message saying "sure, go ahead" is not enough. I keep the signed document with the report.

## 6. Reporting

Reports go to the owner or the programme, never to the public. No screenshots of other people's
data, no customer records, no credentials in a report or a commit.
