# Storage

Elepod persists **no data in the user's filesystem**. Every pod and everything in it lives in a
protected, app-managed store, encrypted at rest.

This document is the canonical statement of where pod content lives and of what follows from it.
[app-behavior.md](app-behavior.md) points here rather than restating any of it. The model itself is
described in elepod-ontologies' [README.md](https://github.com/MeeFoundation/elepod-ontologies/blob/main/README.md).

## Where pod content lives

A pod's entire content is app-internal: its members, tools, graphs, tags, name and id,
together with its note, each member's own meta note, its attachments, the files in its graphs and its chat. None of it is
written to the filesystem, in any form, at any point. There is no folder representing a pod, no
file representing its note, and no directory holding its attachments or files.

The store holds each pod's **pod graph**, into which every tool projects its content, and from
which the app reads that content into its UI (see [The Pod Graph](https://github.com/MeeFoundation/elepod-ontologies/blob/main/README.md#the-pod-graph) in
README.md). A tool's own working format, where it keeps one, is held in the same store.

The store sits alongside the pod's membership store, the append-only event log whose first entry
is the pod's founding event (see [Pod Id](https://github.com/MeeFoundation/elepod-ontologies/blob/main/pod-databook.md#id) in pod-databook.md). A pod is held on the user's own device(s), or, for an organization's own `s:ServiceProvider`, on
Personal Data Network (PDN) nodes hosted by that organization. Apart from one exception a member
opts into, no pod is ever stored by any cloud provider, or any third party of any kind, including
The Mee Foundation: a member who invites a backup service into a pod as a member has that
service's provider keep a copy of that one pod (see
[Inviting Backup Services](app-behavior.md#inviting-backup-services) in app-behavior.md).

## Why

**Crash consistency.** Getting durability and consistency right on top of ordinary files is far
harder than it looks — the failure modes are numerous, poorly documented, and inconsistent across
filesystems and platforms. Dan Luu's [survey of file-consistency
bugs](https://danluu.com/file-consistency/) collects the evidence. A single store the app controls
end to end is the tractable version of the problem.

**Security, which is the product's whole point.** Elepod exists so that two people can share information
directly, end-to-end encrypted, with no corporate intermediary in the middle. Data transmission is
built to that standard. Leaving the same content sitting as plaintext files in the user's
filesystem — where any other process, sync client, backup agent or indexer on the machine can read
it — undercuts exactly the guarantee the transport layer provides. The risk is not acceptable for
notes, and it is not acceptable for attachments or files either. Encryption at rest is therefore a property
of *all* Elepod data, with no carve-out for the unstructured parts.

## What follows from it

- **What a pod is.** A pod is a unit the app manages, identified by its own stable id. Nothing
  marks it in a filesystem, because it is not in one. The reserved `_pod-files` folder that
  marks a pod in this repo is a scaffolding convention only (see below).
- **Per-member state.** What each member keeps for themselves is their tags — category tags, user tags, and the module tags their
  own modules write — and the pod space they place the pod in, all held in that member's own store
  and never shared content. This is what lets two members of a shared pod each classify it however
  they like without touching what the other sees; a sender's category tags and space name cross a
  share only as suggestions the recipient may adopt (see [Tags](https://github.com/MeeFoundation/elepod-ontologies/blob/main/README.md#tags) and
  [Pod Spaces](https://github.com/MeeFoundation/elepod-ontologies/blob/main/README.md#pod-spaces) in README.md). A pod space is no more a folder than a pod is:
  nothing on disk stands for one.
- **A pod's name.** The app's own record of the name is authoritative. A name need not be unique,
  since a pod is resolved by its stable id; a pod the user left unnamed is given `Untitled-N` by the
  app; and some pods share a name across members while others keep one per member (see
  [Naming, Renaming, and Sharing](app-behavior.md#naming-renaming-and-sharing) in app-behavior.md).
- **Attachments.** Every attachment is content every member receives, and no party claims it.
- **Files.** A file is a value in a graph, claimed by that graph's claimant, and it travels with the graph that holds it, to every member who holds that graph.
- **The note.** Exactly one per pod. It supports links to other pods, resolved by target pod id,
  and to the pod's own tools, graphs, files and attachments. It is a rich-text document with Markdown-like
  formatting, kept in a working format of the app's own — one suited to those links and to merging
  concurrent edits by several members — and projected into the pod graph like every tool's content.
  A member can export it as a Markdown file.
- **The meta note.** One per member per pod, the member's own personal note about it, in the same
  format as the note, projected into the member's own copy of the pod graph. It is secret to that member: it stays in their own copy of the pod, syncs
  across their own devices, and never propagates on a share.
- **PKM tools.** Elepod's store is not a PKM vault, and no Obsidian-style tool reads it directly.
  The note's wikilink-style links and its Markdown export are the bridge to such tools.

## What is real Elepod, and what is scaffolding

The app does not exist yet, so elepod-ontologies carries a worked example on disk: `.databook.md`
files in one folder per pod. That on-disk form is development scaffolding in its entirety, and nothing
in it is a commitment about how Elepod stores anything. Which parts ship as Elepod and which are
scaffolding is set out in [What Ships and What Is Scaffolding](https://github.com/MeeFoundation/elepod-ontologies/blob/main/pod-databook.md#what-ships-and-what-is-scaffolding)
in elepod-ontologies' pod-databook.md.
