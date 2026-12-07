# Bug bounty: the plan brief

A public companion to a private ops repo. This file is the whole input for planning. Read it once, then answer the last section.

## Who is running this

One person, a beginner, working alone in Egypt on a laptop. No paid tools, no prior bounty payouts, nobody who will answer an email on his behalf. The accounts sit on HackerOne, where the reputation signal is 0.0.

So every cycle has to be free, doable from a browser and a terminal in one sitting, on a program that accepts a beginner from Egypt, and testable with two accounts he creates himself.

## What has already been tried

Two cycles on Uber's HackerOne program. Both ended with nothing submittable. They are written down here so they are not repeated.

**Cycle 1, subdomain takeover.** 30 Uber hostnames, each checked once for CNAME and A records. 15 had a CNAME, 6 were A-only, 9 had no record. 10 pointed at a third party and were followed up once each. All 10 landed on live infrastructure: Skilljar, Zeroheight, CreatorIQ, Marketo pointing back at Uber's own front end, and CloudFront. Two MuleSoft CloudHub hosts answered with empty 404s, which does not prove an app name is claimable, so they were dropped rather than claimed.

**Cycle 2, broken URL links.** Discovery came from uber.com's own sitemap: 1,612 child sitemaps, 99,292 URLs, 3,085 blog URLs. The first 25 blog pages were fetched and 18 answered HTTP 406 to a normal browser, so the usable sample was 7 pages. From those, 152 links: 38 external domains, all still resolving in DNS, and 30 in-scope links, all 200 or 406, none dead.

**The lesson.** Both dead ends were big targets with mature infrastructure and bot protection. A first finding is more likely on a smaller program with a self-serve product, where the feature can be reached and a missing check is visible from outside.

## Rules that bind every cycle

- Only assets the program lists in scope. If it is not listed, do not touch it.
- One request per host per record type. No loops, no fuzzing, no wordlists, no enumeration frameworks.
- No scanning. Port scans, directory brute forcing and mass subdomain enumeration are excluded by these programs' policies, and are criminal in Egypt outside a program's declared scope.
- No claiming. Do not register a domain, bucket or app name to prove a takeover.
- No other people's data or accounts. Two accounts the tester creates himself, or nothing.
- Stop at the first block. A 403, a 406, a captcha or a WAF page ends that host for the cycle. Do not rotate user agents or headers to get past it.
- Evidence or it did not happen. Every claim needs the exact request and the exact response.

## What Mira should produce

Three things, in this order, in plain English:

1. **A ranked 7-day cycle plan** for 8 to 14 December 2026, one cycle per day, ranked by the chance a beginner gets a finding a human accepts, not by payout size. For each day give the program, the exact in-scope asset, the thing being tested in one sentence, and why it is reachable with free tools. Every day names a program and an asset; "pick a target" is not a cycle.
2. **Exact steps for the top-ranked cycle**, written so they can be followed without judgment calls: the URL to open, what to click or type, the request to send, and the condition that makes the result interesting. Free tools only, each named with its URL.
3. **The evidence to capture at each step**: the request, the response, the timestamp, and the screenshot or saved file. Say which step turns an observation into a finding, and which result means stop.

Keep it under two pages. Leave out anything that needs a paid tool, a company reply, or an asset outside a program's scope.
