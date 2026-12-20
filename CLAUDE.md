# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

How the Elepod app behaves, and the user's Assistant. `README.md` indexes the documents. There are no
build, compile, test, or lint commands yet; the app code will come later.

## Dependencies Point One Way

Elepod is split across three repos:

- [`elepod-ontologies`](https://github.com/MeeFoundation/elepod-ontologies): the data model. It is
  public, and is carried here as the `ontologies/` submodule, pinned to a commit.
- `elepod-app`: this repo.
- `elepod-offer-network`: the design of matched offers and the merchant-facing Elepod offer network. Its repository is not public.

This repo links *down* to `elepod-ontologies`, and never re-explains it. In a document, a link to
it is an absolute GitHub link (`https://github.com/MeeFoundation/elepod-ontologies/blob/main/…`),
because GitHub does not render links into a submodule. In a prompt or a skill, which a coding agent
reads from disk, a path into it goes through the submodule (`ontologies/example/pod-spaces/`).
`elepod-ontologies` never links here. Its `CLAUDE.md` is authoritative for the model:
its rules for where a new term goes, for category concepts, and for term prefixes all apply here.

A rule that holds of the data, such as a domain, a range, a cardinality or a class hierarchy, belongs
in `elepod-ontologies`, not here. This repo states what a user can do and sees.

## Where Things Go

- **`app-behavior.md`**: app behavior, in the general case and at the user level: what a member can do
  and sees, not how the PDN layer beneath implements it.
- **`assistant.md`**: everything about the Assistant. Where an app feature touches the agent,
  `app-behavior.md` carries at most a one-line pointer into `assistant.md`.
- **`storage.md`**: where pod content lives, and why.
- **Worked examples** of Alice Walker's pods stay in `elepod-ontologies`' `example.md`. These docs
  state their rules in the general case and link to it for a walk-through.
- **`notes/`**: after a conceptual change, write `notes/YYYY-MM-DD-<topic>.md`, a concept summary.
  Undecided design questions go in `notes/open-items.md`; delete an item once it is settled.

## Writing Rules

- US English throughout.
- **Secret** and **private** are used only as defined in `elepod-ontologies`' README.md's opening
  "Secret and private" statement. Never use "confidential".
- Docs describe only the current design. They carry no history of how it got that way; git does.
- A user's pods are a flat set, gathered by **tags** and **views** and placed in **pod spaces**:
  never folders, categories, parents or sub-pods.
- Ontology terms appear in backticks with their doc prefixes (`p:`, `pod:`, `podcat:`, `s:`, …), as
  `elepod-ontologies`' CLAUDE.md lists them.

## Testing the Assistant

`/role-play` and `/role-play-session` role-play the Assistant against the example pods in
`ontologies/example/pod-spaces/`, using the prompts in assistant.md's Testing the Assistant section.
Saved sessions are fixed records. Never rerun one, or suggest rerunning it, after a fix.
