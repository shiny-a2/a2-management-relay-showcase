# A2 Management Relay

A small project operations tool for teams that need to track work across several products. It keeps the reason for a decision alongside the next action and helps a reviewer tell what still needs attention.

## Keeping reviews together in 2.5.0

A team can record approved work for the next available time and choose two reviewers. If the author makes a correction, both reviewers check the revised files. A repeated failure goes back to the coordinator for investigation.

## Reviews during a long task in 2.4.1

A team can see when the next review is due during a long task. This helps it check unfinished work before starting another assignment. Reading the overview leaves the review time unchanged.

## Review continuity in 2.4.0

The review list keeps the oldest due item visible and brings forward work from other projects. A missed check stays visible after the next successful run. When a team resumes work, it can verify what already happened before assigning another task.

## When a review stalls

If a reviewer cannot open a test page, another reviewer can check the same version. The team keeps both records and can see who actually verified the result. Changing the files invalidates the review.

## A release in practice

Suppose a team fixes a page that shows the wrong result count. The reviewer checks the proposed change against the last valid page and an empty page. If the code changes after review, the release goes back for another check.

After publication, the team compares the live page with the reviewed version and checks the result on desktop and mobile. The release record keeps the outcome and a way back to the previous version. If delivery is uncertain, the team checks the original attempt before repeating it.

## Resuming a conversation

Version 2.1.1 checks the recipient and the last completed task before the team resumes a handoff. This avoids duplicate conversations while keeping approval requests visible.

## What changed in 2.1.0

- Pending decisions stay visible while a team waits for approval.
- Related reviews can be recorded together. A conflicting edit stops the update so the reviewer can resolve it.
- A missed routine check is easier to spot during quiet periods.

[Read the release notes](CHANGELOG.md)
