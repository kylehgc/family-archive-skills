---
name: publish-check
description: Build, test, privacy-check, deploy and verify a family-archive website or film. Use for any deploy of a family site.
---

## Steps

1. **Merge the branch the live site is deployed from** (usually `main`) into the one you are deploying, right before this build, even if you merged it earlier in the session: another session may have deployed since, and a deploy without its commits takes them off the live site.
   **Build** with the project's one entry point (from memory or the README). Gerechter: `python site/build.py`, then deploy only from `site/cloudflare/`. Christensen: `npm run build` in `site/` and commit `viewer/`, because Pages serves the committed build.
2. **Run every test suite** the project has (for example `site/tests/`, `*.test.mjs`) and any structural verifier (ids resolve, links symmetric, every proven claim sourced, every cited file exists).
3. **Privacy-scan the rendered output**, not only the source:
   - no living person beyond the exceptions written in memory;
   - no private folders, research paths, legal or financial matters or speculation;
   - no prototypes;
   - no sentence cut short by a scrubber (look for clauses ending abruptly near filtered text).
   If a scrubber had to cut text, remove that text from the source file instead.
4. **Read every changed sentence a visitor will see, as a stranger would**, in each language. It is about the family and written for a reader, so take out:
   - anything about how the site was made or what is still to be done (change logs, "we will ask", tools, file paths, "the archive thinks", notes to the team);
   - words that say who the site is not for ("private", "for the family");
   - specifications under a person's name where a person is being introduced.
   Then check each factual claim on the fixed pages (front page, About, the lead of every list) against the project's files, and turn a claim that can be counted or looked up into a test.
5. **Rights-check everything new from outside the family** (scans, photos, screenshots, recordings): read the holder's own terms, give the credit in the form they ask (author, title, licence with link), and keep any file that needs permission out of the build until the holder agrees. Look at what the build copies, not only what pages link to: a folder copied whole publishes every file in it. Keep a permissions list of what is still waiting.
6. **Deploy** once all of that passes. Ask first only if something looks odd.
7. **Verify the served site**, not the status code: the new asset hash in the HTML, image URLs returning image content types, changed pages showing the change. Screenshot the changed pages at desktop and phone width in a clean browser profile, and look before diagnosing anything visual.
8. **Log** the deploy with URL and test counts.

Done when: the build holds every commit already live, tests pass, the privacy scan is clean, every changed sentence reads as written for a visitor and every claim on the fixed pages is checked against the files, every new outside item is credited or held back, the served pages show the change, and the deploy is logged.
