# AGENTS.md

Read this first. It is how agents and people work in this repo. It follows the wi11iamson operating plan (wi11iamson-brand/operating/), and the agent-ready check reads it.

## Purpose
The public website twecontracting.com for Jordan's brother-in-law's contracting business, served by GitHub Pages.

## Owner
jordan

## Agents that work here
- builder: page and copy changes on a branch.
- reviewer: checks each change before Jordan merges.

## Doors
Two-way doors (go ahead, then log it in DECISIONS.md or the pull request): drafts, branches, pull requests, evals, review comments, private previews.
One-way doors (prepare, then stop for Jordan's yes): send, spend, publish, delete, merge-main, contact-people, access-change, sign, client-data. Full list: wi11iamson-brand/operating/policy/doors.yaml.
Merging to `master` publishes the live site, so every merge is a publish door. Changes to the business's wording, prices or contact details also need the owner's okay through Jordan.

## Build and test
```
# No build step: plain HTML, CSS and JS. Open index.html in a browser to preview.
# GitHub Pages serves master at www.twecontracting.com (CNAME).
```

## Evals
Not applicable: a static brochure site with no code to test. Before a merge, open each changed page and check links.

## Data
Public website content only. No customer lists, quotes or personal details beyond the business's published contact information.

## Brand
This is the contracting business's own brand, not wi11iamson's.

## Definition of done
- [ ] Work is on its own branch, one skill or change per branch
- [ ] Evals written and run; pass counts recorded, with and without the change where it applies
- [ ] Independent review by a different agent or person; High findings fixed
- [ ] brand-check passes for anything a wi11iamson customer will see
- [ ] Run cost logged; price never below run cost
- [ ] DECISIONS.md updated; Jordan's yes recorded for any one-way door
