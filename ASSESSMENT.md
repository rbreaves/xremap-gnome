# xremap-gnome assessment

Reviewed 2026-12-22 against `de79b05989308d717429726dab503e116a141851`. Static review only.

Mirror of the upstream GNOME Shell extension that exposes the focused window's app name to the xremap key remapper over D-Bus and an optional local socket. The assessed commit is the upstream version 14 release (GNOME 45-50 support, configurable socket path via environment variable) with no fork-specific changes. The repo has no tests or CI, and its metadata declares a settings schema that is neither shipped nor used.

## Evidence

- `README.md`
- `metadata.json`
- `extension.js`
- `package.sh`

## Initial suggestions

- [Drop or ship the declared settings schema](cards/a193634a-c616-57cc-a39f-f5b1bdf09858.md)
- [Add basic lint and package checks in CI](cards/ce694c6e-f34e-558d-8210-4bea0b76a694.md)
