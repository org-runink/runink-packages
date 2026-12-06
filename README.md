# Runink River package repositories

Signed pacman repositories for [Runink River](https://runink.org). **Packages only — no source.**

Five repositories, one GitHub release each, `x86_64`:

| release | repository | contents |
|---|---|---|
| `runink-base-x86_64` | `[runink-base]` | the base system, rebuilt for s6 without systemd |
| `runink-core-x86_64` | `[runink-core]` | core userspace |
| `runink-desktop-x86_64` | `[runink-desktop]` | the desktop layer |
| `runink-cluster-x86_64` | `[runink-cluster]` | k0s and cluster networking |
| `runink-river-x86_64` | `[runink-river]` | River's own packages |

## Using them

An installed River machine is already configured: `/etc/pacman.conf` includes one mirrorlist per
repository under `/etc/pacman.d/`. To add one by hand:

```
[runink-base]
Include = /etc/pacman.d/mirrorlist-runink-base
```

```
# /etc/pacman.d/mirrorlist-runink-base
Server = https://github.com/org-runink/runink-packages/releases/download/runink-base-x86_64
```

## Verifying what you download

Every package and every database is signed with the Runink release key, and pacman verifies the
signature before installing. A mirror is trusted for availability only, never for content: if an
asset here were replaced, the signature check would fail and pacman would refuse it.

The key fingerprint and the key itself are published at
<https://runink.org/.well-known/gpg-key.txt>. Import it into pacman's keyring before first use;
`docs/REPOSITORY.md` in the River repository has the exact commands.

## What this repository is not

It holds no source code, no build scripts and no issue tracker. Report a problem with a package
against the River repository, not here. Releases are replaced in place as packages are rebuilt, so
asset URLs are stable but their contents change.

Licensing follows each package: the Arch rebuilds keep their upstream licences, and River's own
packages carry theirs. Nothing here is covered by a single project licence.
