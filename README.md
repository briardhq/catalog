# The Briard app catalog

What a [Briard](https://github.com/briardhq/briard) node can install. Nodes read the published copy
at `https://get.briard.io/catalog/`, signed; this repository is where it is edited and tested.

```
catalog/<app>/<version>.json   one version of one app, kept for good
catalog/main.json              the list as it stands here: each app's newest version, by the SHA-256 of its file
catalog/latest.json            the published list, copied here when it is published; never edited by hand
catalog-upstream.json          the upstream tag of an app's release, where it is not the bare X.Y.Z;
                               and which containers run an image built here, not an upstream's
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

`main.json` is what is edited and what the tests run; `latest.json` is what nodes are served. The
two agree except where something here is ahead of what is published.

A nightly run finds the newest upstream release of each published app, tests it (its VM tests, the
upgrade from the published version, an audit of its image, a fresh install on stock Ubuntu) and
proposes it; it is published once the owner merges it in
[briardhq/signing](https://github.com/briardhq/signing), and publishing brings the version file,
the published list, its image's hash and the version's line in `main.json` here.

Nothing publishes `main.json` on its own. An installable app's line that differs from the published
one (a new version written by hand, an edited line) is put through the same tests and proposed when
a maintainer asks for it. A version may name the oldest Briard that can run it (`minBriard`); a
node below it is told to update Briard first, so such a version is proposed only once the stable
release carries that Briard, and waits here until then. Any other list change (a line removed, or a
not-yet-installable app's line edited) goes to briardhq/signing as a pull request by hand, with
the same edit committed here.

**A version names one part per container**, in their order, joined by `-`. Most apps run one
container and their version is its upstream's. Files runs two: `2.0.2-4.25.1` is Files 2.0.2 with
Samba 4.25.1, the image its drive is served by. That image is the one this catalog does not pull
from an upstream: briard's recipe (`catalog/samba-image.nix`) builds it against the head of the
nixpkgs channel briard follows, and the nightly run builds and publishes a new one to
`ghcr.io/briardhq/catalog/samba` when Samba's version there moves. A change made by hand under
unchanged upstreams adds a fourth number: a rebuild for a fix in a library under the same Samba,
or how an entry runs (`2.1.0-4.25.1.1` sets Files' `GOMEMLIMIT`, which its next versions keep).
Docker runs two as well: `29.10.1-3.2.1` is Docker's engine 29.10.1 with Arcane 3.2.1, the page
it is run from, whose version moves only when the engine's does. Its engine is listed first: the
first container that mounts an app's data takes its start member, and the others start after it.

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
  needs `minBriard` at the first release that reads the field, since an older node refuses a
  field it does not know. An app whose own containers are whatever the household gives it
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
