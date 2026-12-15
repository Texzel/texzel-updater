# texzel-updater: the signed list of Texzel releases

Texzel programs read this repository to learn which releases are genuine. It holds public keys, signatures and release records, and no program code.

[Texzel](https://texzel.com) is a self-hosted platform for voice recordings, with a server, a phone app, a tray app and recorder firmware. The list uses the format of [The Update Framework](https://theupdateframework.io) (TUF). A program that checks it refuses a changed file, an older list and a list that nobody has renewed.

There is no Texzel release in the list yet. Today it holds the keys, the list of revoked extensions (which is empty) and the daily signatures.

## Check it yourself

You need git and [uv](https://docs.astral.sh/uv/). The second command downloads the published list, starts from the first root file in your clone, and checks every signature and expiry date.

```sh
git clone https://github.com/Texzel/texzel-updater && cd texzel-updater
uvx --from "git+https://github.com/Texzel/texzel-updates@v0.2.0" texzel-release verify \
  --url https://raw.githubusercontent.com/Texzel/texzel-updater/main --root metadata/1.root.json
```

```
verified: root version 1, 1 targets download and match.
```

To see the version and the expiry date of each file, run `texzel-release status --repo .` the same way.

## What is in here

| File | What it says | Signed by |
|---|---|---|
| `metadata/N.root.json` | Which keys are trusted for each role | 2 of 3 root keys |
| `metadata/N.targets.json` | The releases, and the key that may sign for extensions | The targets key |
| `metadata/N.extensions-verified.json` | The list of revoked extensions | The extension key |
| `metadata/N.snapshot.json` | The current version of the files above | The online key |
| `metadata/timestamp.json` | The current snapshot. It expires after 7 days | The online key |
| `targets/` | The listed files, with their SHA-256 in the name | Through their entry in the metadata |
| `revoked.yaml` | A readable copy of the list of revoked extensions | The copy in `targets/ext/` is the signed one |

`N` is the version number. The old root files stay here, so a program that knows an old set of keys can follow each change to the newest one.

## The daily commit

A machine signs the snapshot and the timestamp again every day, which is why most commits here say "Refresh". Its key cannot add a release. If the commits stop, programs refuse the list after 7 days and stay on the version they have.

## Changes

[texzel-release](https://github.com/Texzel/texzel-updates) writes and signs these files. Please do not edit them by hand or send a pull request for them, because one changed byte in a signed file fails the check. You can also use the tool to sign a list for your own build of Texzel.

To report a security problem, see the [security page](https://github.com/Texzel/.github/blob/main/SECURITY.md).

## Licence

This list is data, and it is released under [CC0 1.0](LICENSE). Anyone may copy, mirror or reuse it without asking.
