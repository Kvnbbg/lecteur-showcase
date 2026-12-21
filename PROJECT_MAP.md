# Project map: Public documentation for a private reader

## Where you are

Use the [README and feedback path](README.md); the live reader is at [techandstream.com/lecteur](https://techandstream.com/lecteur). This repo does not contain its implementation.

## What you can change

Edit evaluation instructions and documentation; report a concrete accessibility issue with a small shareable text. Do not implement product changes in this repo.

## What stays out of scope

Do not upload user documents, private source, account data or screenshots containing them. Do not claim a browser store approved an extension unless the official listing is verified.

## Interactions, units and invariants

Import/open → display controls → position → optionally start audio. Position is a place in the logical text, not the old scroll percentage. After font-size changes, check whether the same sentence is visible; check separately that audio starts only on request.

## Resources and verification

No build or paid service needed for public feedback. Record browser, device or viewport, document type, expected behavior and actual result; report untested browsers explicitly.

## Mission brief: go, hold or return

- **Go:** the task, permitted paths, test environment and safe return point are clear. Record the branch or starting commit.
- **Hold:** a dependency, credential, unverified measurement or unclear permission blocks the next step. Do not spend or consume a shared quota to see what happens.
- **Return:** stop on an unexpected write, use the project's documented recovery route, and preserve the error and the last known state. A reversible local edit is not the same as a live deployment.

Report the observation, unit and window; for an actual budget, use `remaining = approved limit − measured usage`. If either value is unknown, the remainder is unknown. A game resource follows its documented rules, not the compute or money budget.

## Before handing back a change

State the affected paths, one useful outcome, the command or manual check actually run, and the remaining uncertainty. Choose the smallest repeatable check before running a full stack. For any resource you touch, define its unit, what can change it, its bounds, and the zero or error case. Do not silently turn a quota, game balance or activity count into money.
