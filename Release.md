# Release verification

[Project home](https://github.com/LML-Studio/TalonQuill/blob/cedf788b92e18624e4f824cb585751a474ccf833/README.md) · [Tests](https://github.com/LML-Studio/TalonQuill/wiki/Engineering) · [In-game acceptance](https://github.com/LML-Studio/TalonQuill/wiki/Acceptance)

## 3.0.1 preview

| Property | Recorded value |
| --- | --- |
| Installable asset | `Talonquill-3.0.1.zip` · [Release availability](https://github.com/LML-Studio/TalonQuill/releases) |
| Size | 3,972,753 bytes |
| SHA-256 | `b7fb633bd6374a6fef8e6b7075b8f651c3565c4c10c992e52e14e5eed0a69dc8` |
| Target | World of Warcraft Forever 1.60.1 · Interface 16001 · camelot |
| Install path | `_forever_/Interface/AddOns/Talonquill/Talonquill.toc` |
| Contents | 10 Lua files, one manifest, one binding XML, one README, 12 textures, two sounds, three fonts and two license notices |
| Evidence | [Per-file hashes](https://github.com/LML-Studio/TalonQuill/blob/cedf788b92e18624e4f824cb585751a474ccf833/docs/Contents.sha256) · [Known issues](https://github.com/LML-Studio/TalonQuill/wiki/Known-issues) · [Release notes](https://github.com/LML-Studio/TalonQuill/blob/cedf788b92e18624e4f824cb585751a474ccf833/CHANGELOG.md) |

The [source folder](https://github.com/LML-Studio/TalonQuill/tree/cedf788b92e18624e4f824cb585751a474ccf833/Talonquill) works independently of the ZIP. The GitHub source archives include documentation and tooling. Use the named installable asset for the addon manager or manual installation. It contains just the addon folder. A manual extraction must yield exactly one top-level Talonquill directory containing Talonquill.toc.

## Check a download

Run from the checkout matching **v3.0.1** with Python 3.12. Supply the path to your downloaded asset.

```sh
python -B tools/verify.py --zip path/to/Talonquill-3.0.1.zip
```

The verifier checks each payload byte against the checkout, the committed inventory and the archive hash. It also checks the archive paths, CRCs and install layout without extracting or running addon code. The original build contains no character state, game files, Auctionator database or migration utility.

## Build a local candidate

```sh
python -B tools/verify.py --build
```

This writes a new archive under `dist/` with fixed entry times. Local builds can have different ZIP metadata and hashes from the recorded download. The verifier compares every uncompressed file to the checkout. After a deliberate version change, review the files and use `python -B tools/verify.py --inventory` to refresh the per-file hashes before packaging. The build uses exclusive creation. If a local ZIP already exists, move it to a backup location before repeating the build. For a new release, record the final asset digest in the `RELEASE` mapping in [the verifier](https://github.com/LML-Studio/TalonQuill/blob/cedf788b92e18624e4f824cb585751a474ccf833/tools/verify.py), keep existing version entries and verify the exact download with `--zip`. Update the release evidence and run the [test matrix](https://github.com/LML-Studio/TalonQuill/wiki/Acceptance) for the new candidate.

## Upgrade and recovery

Back up the existing addon and per-character settings with the game closed. Disable duplicate editions. Check bindings after changing editions. To roll back, restore the matching folder and backup together with the client closed. Do not attach that backup to an issue.


[Field guide](https://github.com/LML-Studio/TalonQuill/wiki/Home)
