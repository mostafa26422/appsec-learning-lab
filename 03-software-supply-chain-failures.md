# A03:2025 Software Supply Chain Failures

[Back to the index](README.md) | [OWASP reference](https://owasp.org/Top10/2025/A03_2025-Software_Supply_Chain_Failures/)

## What it is

New as its own category in the 2025 list, and it covers everything you did not write yourself: the
dependencies, the build, the pipeline, the artefacts. If an attacker can get code into a library
you install, a GitHub Action you run, or a package you publish, they are inside without touching
your code.

Common shapes: an outdated dependency with a known CVE, a typosquatted package name, an unpinned
action in a workflow, a lockfile that does not match, a token with more permission than the job
needs, a build artefact nobody signed.

## Where to practise it

This one is about my own small projects, not the lab apps. Any repository with a `package.json` or a
workflow file will do, including this one.

## Exercise

1. Take a small project of mine with dependencies. Run `npm audit` and read the output properly:
   which package, which CVE, which version fixes it, and whether the vulnerable path is actually
   reachable.
2. Open the lockfile and find one dependency that was pulled in by something else. Write down the
   chain: my package, the direct dependency, the transitive one.
3. Look at `.github/workflows/*.yml` in any repository I own. Are the actions pinned to a commit
   SHA or to a tag like `@v4`? A tag can be moved; a SHA cannot.
4. Check the permissions block on a workflow. If it does not exist, the job gets the default token,
   which is usually more than it needs.
5. Search for a package name that is one letter off a popular one and see whether it exists. That is
   how typosquatting works, and it is why lockfiles and review matter.
6. Write down the three changes that would most reduce my own supply chain risk.

## What the fix looks like

- Pin dependencies, commit the lockfile, and update deliberately rather than automatically.
- Run dependency review in CI and fail the build on a new high severity advisory.
- Pin GitHub Actions to a full commit SHA and set `permissions:` to the minimum.
- Generate an SBOM so you know what is actually in the artefact.
- Sign releases, or at least publish checksums.
- Treat a new dependency as a decision, not an accident.

## What I actually did

Not run yet. This section will hold the audit output, the dependency chain I traced, and the
workflow change I made.
