# The Briard app catalog

What a [Briard](https://github.com/briardhq/briard) node can install. Nodes read the published copy
at `https://get.briard.io/catalog/`, signed; this repository is where it is edited and tested.

```
catalog/<app>/<version>.json   one version of one app, kept for good
catalog/main.json              the list as it stands here: each app's newest version, by the SHA-256 of its file
catalog/latest.json            the published list, copied here when it is published; never edited by hand
catalog-upstream.json          the upstream tag of an app's release, where it is not the bare X.Y.Z;
                               which containers run an image built here, not an upstream's; and
                               where a container that moves with the first reads its version
catalog-images.json            the hash nix checks each pulled image against (tests only)
```

A version file is a Briard app manifest (briard's `shared/manifest`), its images pinned by digest.
Only the list is signed; a node checks each version file against the hash its line names.

**The bytes are the identity.** A node keeps a version file's exact bytes, and any change to them —
a reordered field, a trailing newline — is a new version of the app to every household. Never edit
a published version file; write new ones with `jq -cj` (no trailing newline).

## The list

One entry per line: `name`, `title`, `functionality` (two to five words), `description`, `icon` (an
SVG data URI, at most 16 KB), `homepage`; and for an installable app `available`, `version` and
`identity`. A node offers an update when the listed identity differs from the one it runs, and never
installs one unasked. Apps not yet installable are listed for households to ask for. Icons:
`THIRD-PARTY.md`.

## New versions

A change moves through one line: `main.json` here, then the tests, then the dev machines' list,
then [briardhq/signing](https://github.com/briardhq/signing), then `latest.json`, what nodes are
served.

- **`main.json` gets every change.** A maintainer writes here; a nightly run finds the newest
  upstream release of each app this list names, bumps the app from its line here, and commits
  what passes back here, its version file, its line and its image's hash.
- **The tests:** each app's VM tests, the upgrade from the published version, an audit of its
  image, a fresh install on stock Ubuntu. Each run tests the new versions it found and any line
  here the dev machines' list lacks.
- **The dev machines' list** is the lines here that passed.
- **Signing** is proposed the lines of that list that are ahead of what is published, and that
  need no Briard newer than the stable release. A version may name the oldest Briard that can run
  it (`minBriard`); a node below it is told to update Briard first, so such a version waits on the
  dev machines' list until the stable release carries that Briard.
- **`latest.json`** is what the owner merged there, copied here when it is published.

One way around the line: an urgent version of a published app is written from the published file,
tested the same way, and proposed alone, while the line here waits for the stable release. The
next bump here overtakes it. Any other list change (a line removed, or a not-yet-installable app's
line edited) goes to briardhq/signing as a pull request by hand, with the same edit committed here.

**Each container names its version** (its `version`: its upstream's release, or for an image built
here the release it packages), and the file names none of its own. A household is told the first
container's; the list names the file by it and the first seven hex digits of the file's SHA-256, so
two files under one version have two names. Home Assistant runs two: `2026.12.1.08a7c0f` is Home
Assistant 2026.12.1 with the Matter Server 1.5.5, which runs only once Home Assistant connects to
it. Its household is told `2026.12.1`, and of a file in which only the Matter Server moved,
`2026.12.1 · Matter update`; of one in which no container moved (how an entry runs, a rebuild),
`2026.12.1 · settings update`. A container after the first moves only with the first, except
Samba below. The first container that mounts an app's data takes its start member, and the
others start after it: Docker lists its engine first and Arcane, the page it is run from, second.

Files runs two: Files and Samba, the image its drive is served by. That image is the one this
catalog does not pull from an upstream: briard's recipe (`catalog/samba-image.nix`) builds it
against the head of the nixpkgs channel briard follows, and the nightly run builds and publishes a
new one to `ghcr.io/briardhq/catalog/samba` when Samba's version there moves, which is often a
security fix, and so moves on its own.

A file written before containers named their versions names one part per container in its own
`version`, joined by `-` (`2.0.2-4.25.1` is Files 2.0.2 with Samba 4.25.1), and is listed under it;
a fourth number in a part was a change made by hand under the same upstreams. Those files are kept
as they are.

A node ignores a field it does not know, so a version that adds one runs on an older Briard as if
the field were not there. One that changes how the app runs, where its data lives or who reaches it
names `minBriard`. The catalog's check refuses a field it does not know.

## Adding an app

A new entry needs its sizes and memory measured once:

```sh
skopeo copy docker://<image@digest> dir:/tmp/img
jq '[.layers[].size] | add' /tmp/img/manifest.json                       # size
for l in $(jq -r '.layers[].digest' /tmp/img/manifest.json); do zstd -dc "/tmp/img/${l#sha256:}"; done | wc -c   # installedSize
```

An entry declares its app's memory in two figures, both in MB and both measured on a node with
the app holding data, as the sum of its container's anonymous memory and what it has in swap
(the cgroup's `anon` and `memory.swap.current`), sampled once a minute:

- `minMemoryMB` is what the app typically holds: the median over an hour of ordinary use. The
  name is older than the meaning; it is not the least the app runs in. A node grows its VM to
  hold it before the app starts, and before installing the app.
- `peakMemoryMB`, optional, is the most the app held during its heaviest ordinary work (a
  library scan, a full sync, a shelf of covers resized at once) on a large install: with far
  more in the app than a new household has. It is a ceiling, so it errs high: a peak under an
  install's real size has an app that is only large killed or reported. An app whose size is
  the household's doing (Home Assistant and its integrations) declares none. An entry that
  leaves it out has four times `minMemoryMB`. Twice the peak is the container's memory limit, and an app that
  stays over its peak for half an hour is reported to the household. An entry that declares one
  needs `minBriard` at the first release that reads the field, since it changes how the app
  runs. An app whose own containers are whatever the household gives it
  (Docker's engine) declares `-1`, no ceiling: it has no limit, is never reported for its size
  and never restarted to make room, and its `minMemoryMB` is the app with nothing in it plus a
  margin for the first containers the household runs (Docker: 65 MB measured, 256 declared).
  That value too needs `minBriard` at the first release that reads it.

A changed figure is a new entry, as any change to an entry's bytes is. Anything the app needs
beyond what a manifest can express is product code in briard, keyed on the app's name.

## Checks

```sh
nix build github:briardhq/briard#catalog-test --override-input catalog path:.
```

parses every file the way a node does, holds each app to what briard's code for it assumes, and
refuses a version whose image has no hash in `catalog-images.json` (build an app's VM test with the
hash missing and nix prints the one to add). CI runs it on every push.
