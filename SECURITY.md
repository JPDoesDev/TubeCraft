# Security

## Reporting a problem

Please report a security problem in private, not in a public issue: open
[a private report](https://github.com/JPDoesDev/TubeCraft/security/advisories/new) (the
**Security** tab, **Report a vulnerability**). You should hear back within a week.

Fixes go into the latest release; older versions are not patched.

## What the plugin can do

TubeCraft is a WebAssembly component that SolidCraft runs in a sandbox. It asks for one
capability, `commands`, and for the commands listed under `runtime.commands` in
[`plugin.json`](tubecraft/plugin.json): it reads the open design and adds, cuts and removes
bodies in it, as one undo step. It has no access to files, folders or the network. SolidCraft
shows this list before you install.

The design it reads is treated as data from anyone: sizes and lengths out of range are refused
or skipped with a warning.

## Checking a release

The release zip is built by the [release workflow](.github/workflows/release.yml) from the
tagged source, not on a developer's machine. Each release gives the zip's SHA-256, and a build
attestation you can check with the GitHub CLI:

```sh
gh attestation verify tubecraft-<version>.zip --repo JPDoesDev/TubeCraft
```

Install only a zip from this repository's [releases](https://github.com/JPDoesDev/TubeCraft/releases).
