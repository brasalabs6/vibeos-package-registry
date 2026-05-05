# VibeOS Package Registry

Public static fallback registry for VibeOS Store package artifacts.

- Primary MVP registry remains Cloudflare R2 until explicitly changed in `brasalabs6/vibeos` specs.
- This repository hosts browser-readable catalog, manifest, and `.nxpkg` files for GitHub-backed validation.
- Generated from extracted installable repositories without Cloudflare/R2 secrets.

Catalog URL:

```text
https://raw.githubusercontent.com/brasalabs6/vibeos-package-registry/main/packages/manifests.json
```

## Repository Docs

- `README.md`
- `SPECs.md`
- `MIGRATION.md`
- `TODO.md`
