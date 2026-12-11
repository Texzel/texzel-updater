# Texzel update repository

The signed release list of every Texzel part, in The Update Framework (TUF) format. Clients (server, tray, app, box stack) read `metadata/` and the files in `targets/`, and check every signature before they install anything.

This folder holds only public keys, signatures and release files. It is made and signed with `texzel-release` from the `texzel-updates` repository. Do not edit these files by hand: a changed byte fails the check on every client.

* `metadata/N.root.json`: the trusted keys, signed by 2 of 3 root keys.
* `metadata/N.targets.json`: the releases, signed by the targets key.
* `metadata/N.snapshot.json`, `metadata/timestamp.json`: re-signed every day by the online key, so a client can tell an old list from a current one.
