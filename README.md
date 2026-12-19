# Elepod App

Elepod is a free, open-source application under development at The Mee Foundation. It holds a
person's information in **pods**, which they share directly with the people and organizations it
concerns, end-to-end encrypted, with no corporate intermediary in the middle.

This repository documents what the app does with that information. The data model itself — the
ontologies, their SHACL shapes and the worked example of Alice Walker's pods — lives in
[elepod-ontologies](https://github.com/MeeFoundation/elepod-ontologies), which this repository
carries as the `ontologies/` submodule.

## Documents

- [app-behavior.md](app-behavior.md): how the app behaves on top of the data. It covers pod
  lifecycle, permissions, naming and sharing, pod spaces, finding pods by tag and by property,
  persistent views, the tool areas, services and the Pod Interface, and connectors.
- [assistant.md](assistant.md): the user's Assistant, an AI agent acting for that one user. It covers
  the Assistant experience, its instructions, its actions, its control rules, and how to test it.
- [storage.md](storage.md): where pod content lives (a protected, app-managed store, encrypted at
  rest), and why.
- [assistant-tests/](assistant-tests/) and [assistant-sessions/](assistant-sessions/): role-played
  tests and continuous sessions of the Assistant against the example pods.
- [notes/](notes/): dated concept notes recording design decisions, and
  [notes/open-items.md](notes/open-items.md), the questions not yet decided.

## Getting Started

Clone with the submodule, since the Assistant tests read the example pods from it:

```bash
git clone --recurse-submodules https://github.com/MeeFoundation/elepod-app.git
```

In an existing clone, run `git submodule update --init`. To move to a newer version of the
ontologies, run `git submodule update --remote ontologies` and commit the new pin.
