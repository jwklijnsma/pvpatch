# Publishing the agent as an APT repository

pvpatch has no public APT repository. (The one at mirror.prepaid-host.io
belongs to [hvpatch](https://github.com/prepaid-host/hvpatch) and serves the
`hvpatch` package.) This page describes how to run your own.

With the unattended pipeline, `builder/apt-repo.sh` does it on every run: when
a new release is out, it downloads the package, checks it against the
release's `SHA256SUMS`, verifies the release's signed build provenance with
cosign (signer: the release workflow at exactly that tag, subject: exactly
these bytes), and signs a new index with the archive key (`APT_KEY`). By hand:

Goal: on a Proxmox VE node,

```
curl -fsSL https://apt.example.org/pvpatch.asc -o /usr/share/keyrings/pvpatch.asc
echo "deb [signed-by=/usr/share/keyrings/pvpatch.asc] https://apt.example.org trixie main" \
  > /etc/apt/sources.list.d/pvpatch.list
apt update && apt install pvpatch
```

APT repositories are signed with OpenPGP, separately from the livepatch
manifests (minisign). Use a dedicated key for the archive.

## 1. Build the package

CI builds `pvpatch_<version>_amd64.deb` on Debian trixie (`make deb`, see
`.github/workflows/ci.yml`). Releases are tagged `v<version>`; the version
in `debian/changelog` must match.

## 2. Create the archive key (once, offline)

```
gpg --quick-gen-key "pvpatch APT archive <archive@example.org>" ed25519 sign 3y
gpg --armor --export <KEYID> > pvpatch.asc
```

Keep the secret key on a hardware token or an offline machine. Only the
release job may use it.

## 3. Maintain the repository with reprepro

```
apt/conf/distributions:
  Origin: pvpatch
  Label: pvpatch
  Codename: trixie
  Architectures: amd64
  Components: main
  Description: pvpatch agent for Proxmox VE 9
  SignWith: <KEYID>
```

```
reprepro -b apt includedeb trixie dist/pvpatch_0.2.0-1_amd64.deb
```

`reprepro` writes `dists/` and `pool/` and signs `InRelease` and
`Release.gpg`. Alternatives are `aptly` (snapshots, publishing to S3) and
plain `dpkg-scanpackages` with `apt-ftparchive` (no tooling, more manual).

## 4. Host it

The `apt/` directory is static. Options:

- **Own web server or object storage** behind HTTPS, ideally the same
  infrastructure as the livepatch repository, on a separate host name
  (`apt.…` and `klp.…`).
- **GitHub Pages** from a `gh-pages` branch. This is free and sufficient for
  the agent package. Mind the size limits if you ever want to host modules
  there too.

## 5. Automate

A release workflow on tag `v*`: build the `.deb` → `reprepro includedeb` →
sign on the release runner → upload. The archive key stays out of normal CI
secrets, just like the manifest and module keys.

## Package contents

`/usr/sbin/pvpatch`, systemd units, the configuration template
`/usr/share/pvpatch/pvpatch.toml` (copied to `/etc/pvpatch/pvpatch.toml` on
first installation; not a conffile, so upgrades never prompt), empty
`/etc/pvpatch/trusted.d/` and `hooks.d/`. The boot unit is enabled; the auto
timer is installed but disabled. Trusted keys are not part
of the package: project builds would ship a separate
`pvpatch-archive-keyring`-style package with the project's manifest key,
self-hosters put their own key into `trusted.d/`.

## Nodes that ran hvpatch or pve-klp

pvpatch is based on hvpatch, which was called pve-klp up to 0.1.6. The
`pvpatch` package conflicts with and replaces both: installing it removes the
old package and, once, copies `/etc/hvpatch/` (configuration with paths
rewritten, trusted keys, hooks, module certificate) and `/var/lib/hvpatch/`
(state with the anti-rollback history, module cache) to the new locations;
the same for pve-klp. An enabled auto timer stays enabled. A loaded livepatch
(`klp_hvp_*`, `klp_pve_*`) stays active and is recognised as pvpatch's own,
so the next level replaces it.

Afterwards the old directories are no longer used; `dpkg --purge hvpatch`
(or `pve-klp`) removes them, except trusted keys and hooks.
