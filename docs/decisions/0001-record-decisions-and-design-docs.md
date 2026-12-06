---
title: "Record decisions and design docs in this repo"
status: accepted
date: 2026-12-06
---

# Record decisions and design docs in this repo

## Context and problem statement

Role READMEs explain how to use each role, and code comments explain individual tasks. Two things have no home: the reasons behind key choices (decisions), and how the parts of a larger collection work together (design). Some collections, such as `deamen.patching`, are complex enough to need both. A folder in every collection would be mostly empty and add places to look.

## Decision drivers

- Few places to look.
- Design docs should ship with the collection they describe.
- Decision history is for maintainers, not collection users.
- Everything here is public.

## Considered options

- One decision log for the repo, and design docs only in collections that need one
- A `docs/decisions/` and `docs/design.md` in every collection
- No decision records or design docs

## Decision outcome

Chosen option: "One decision log for the repo, and design docs only in collections that need one".

- **Decisions** live in `docs/decisions/` at the repo root, one file per decision, numbered `NNNN-<collection>-<topic>.md` (omit the collection when the decision covers the repo). They use the [MADR](https://adr.github.io/madr/) format. Galaxy builds each collection from its own directory, so these files are not released.
- **Design docs** live in `<collection>/docs/design.md`, only when the collection's flow cannot be understood from its role READMEs. Never add an empty `docs/` folder for consistency. They ship to Galaxy with the collection.
- **Public content only.** No real hosts, networks or site details in either.
- A decision record is never edited to reverse it. Write a new record and set the old one's status to `superseded by NNNN`.

### Consequences

- Good, because there is one place for decisions and design docs appear only where they help.
- Good, because Galaxy users get the design of complex collections.
- Bad, because a design doc must be kept in step with the code; review it in any PR that changes the flow it describes.

## More information

- First design doc: [`deamen.patching`](../../collections/ansible_collections/deamen/patching/docs/design.md).
