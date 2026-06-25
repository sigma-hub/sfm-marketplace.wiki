# Submitting to the Marketplace

To list your extension in the Sigma File Manager marketplace, add it to the official [sfm-marketplace](https://github.com/sigma-hub/sfm-marketplace) marketplace.

## Prerequisites

1. Public GitHub repository
2. Valid `package.json` in repository root, including a working **`main`** entry when the extension runs code. Theme-only and icon-theme-only API extensions can omit `main`; see [Getting Started](Getting-Started)
3. At least one release tag (e.g., `v1.0.0`) whose tree contains everything the extension needs at runtime, including **`dist/`** if your entry points there
4. README with usage instructions

## Release readiness

Complete the steps below before opening a marketplace pull request.

1. Finish [Getting Started](Getting-Started) through local testing: `package.json` metadata is final (`id`, `name`, `publisher`, `repository`, `categories`, `tags`, `permissions`, `engines`), template starter IDs are removed from `package.json` and source files, locales match your UI, and `main` points to a built file that exists when the extension runs code.
2. Commit the built runtime files your extension needs, usually `dist/` for code-based extensions.
3. Do not publish `node_modules` (keep it out of the tagged tree users install from).
4. Create a Git tag such as `v1.0.0` whose tree contains everything the extension needs at runtime.

Tag-based installs use a Git archive. The host does not run `npm install` or `npm run build` for users.

## Submission Steps

1. **Fork** the [sfm-marketplace](https://github.com/sigma-hub/sfm-marketplace) repository

2. **Add an entry** to `registry.json`:

```json
{
  "id": "your-username.extension-name",
  "name": "Your Extension",
  "description": "Clear description of what it does",
  "publisher": {
    "name": "Your Name",
    "url": "https://github.com/your-username"
  },
  "repository": "https://github.com/your-username/your-extension",
  "featured": false,
  "categories": ["Productivity"],
  "tags": ["keyword1", "keyword2"],
  "releaseMetadata": {
    "1.0.0": {
      "integrity": "sha256:<release-zip-sha256-hex>"
    }
  }
}
```

3. **Open a Pull Request** against the main branch

## Submission Guidelines

**Identity and repository**

- Use `publisher.extension-name` (lowercase, hyphens allowed). The marketplace **`id` must match** the `id` in the extension `package.json` exactly.
- Use your own GitHub user or organization as the publisher prefix. Do not use `sigma`, `sigma-file-manager`, `sfm`, `sigma-hub`, or another official-looking prefix for community extensions.
- The manifest **`publisher`** and marketplace **`publisher`** should identify the real maintainer and link to the maintainer's GitHub profile or organization.
- **`repository`** must be a public GitHub URL in the form `https://github.com/<owner>/<repo>`—the same repository used for releases and tags.
- Do not use the Sigma File Manager logo, official badges, or wording such as "official" unless a maintainer has approved it.

**Marketplace copy**

- **`name`** and **`description`** in `registry.json` are what users see in the marketplace (the marketplace description is curated, not pulled from `package.json`). Keep them accurate and not misleading. Length limits apply (`name` up to 50 characters, `description` between 10 and 500 characters—see `registry.schema.json`).
- For visual extensions such as themes, include [`media`](Manifest-Reference#media) previews when practical so users can see what they are installing.

**Versions and integrity**

- **`releaseMetadata`** is optional. When present, its keys use semantic versions **without** the `v` prefix (for example `1.0.0` for Git tag `v1.0.0`). Include an entry for each published version you list.
- Each **`integrity`** value must match the SHA-256 of the **actual GitHub release ZIP** for that version. Recompute it whenever the release artifact changes.
- If you omit `releaseMetadata`, the app still discovers versions from Git tags but skips archive integrity verification.

**Listing flags**

- Do not set **`featured`** to `true` unless a maintainer has agreed; that flag is reserved for curated highlights.

**Quality, safety, and documentation**

- No malicious code or unauthorized data collection.
- Provide useful, working functionality and clear documentation (README with usage).
- If the extension uses the network, remote APIs, or collects data beyond what users would reasonably expect, **explain that in the README**.
- **`permissions`** in `package.json` should match what the extension actually does.

**Manifest and tooling**

- Make sure **`engines.sigmaFileManager`** reflects real compatibility; installs enforce it.
- If the extension depends on newer extension APIs, set **`engines.extensionApi`** to the matching `@sigma-file-manager/api` range.
- If the extension depends on **external tools**, declare them in `package.json > binaries` and ensure every shipped asset is verifiable (explicit `integrity` or checksum files next to the download URL). That is separate from `releaseMetadata` and lives in the extension manifest, not in `registry.json`.
- Keep [`media`](Manifest-Reference#media) previews lean—large images or video inflate the release archive; optimize before you tag.

**License and attribution**

- The repository should include a **license** consistent with the SPDX identifier in `package.json`. Credit or license third-party assets (icons, fonts, bundled binaries) as required.

**Naming and duplicate listings**

- Do not name or describe the extension in a way that **implies an official Sigma File Manager product** unless it is published under the authorized `sigma-hub` organization or another explicitly approved account.
- Avoid **duplicate marketplace entries** for the same extension under different ids unless there is a clear reason (for example a maintained fork with a new owner).

**Maintenance**

- Keep the **GitHub repository active enough** to handle issues and compatibility updates when reasonable.

## Publishing Updates

To release a new version of an already-listed extension:

1. Bump `version` in your extension `package.json` (for example `1.0.0` to `1.1.0`).
2. If the extension runs code, rebuild (`npm run build`) and commit the updated `dist/` output.
3. Create a new Git tag matching the version (for example `v1.1.0`).
4. Push the tag to GitHub.
5. If your marketplace entry uses `releaseMetadata`, add a new key for the version with the SHA-256 of the new release ZIP:

```json
"releaseMetadata": {
  "1.0.0": { "integrity": "sha256:<hex>" },
  "1.1.0": { "integrity": "sha256:<hex>" }
}
```

6. Open a pull request against the marketplace repository with the updated `releaseMetadata`.

The app discovers new versions automatically from GitHub release tags (`v*` pattern). If your entry does not use `releaseMetadata`, no marketplace PR is needed for routine updates — just push the new tag.

## Available Categories

| Category | Description |
|----------|-------------|
| `File Management` | File operations, organization |
| `Media` | Image, video, audio processing |
| `Security` | Encryption, privacy tools |
| `Backup & Sync` | Backup, synchronization |
| `Productivity` | Workflow automation |
| `Search & Filter` | Advanced search, filtering |
| `Appearance` | Themes, visual customization |
| `Integration` | Third-party services |
| `Developer Tools` | Development utilities |
| `Example` | Demo extensions |
| `Other` | Miscellaneous |

## Marketplace Badges

| Badge | Meaning |
|-------|---------|
| **Official** | Created by the Sigma File Manager team (`sigma-hub` organization) |
| **Community** | Third-party extension |
| **Featured** | Highlighted in the marketplace |

## Marketplace JSON schemas

The [sfm-marketplace](https://github.com/sigma-hub/sfm-marketplace) repository includes JSON schemas for validating curated data:

| File | Purpose |
|------|---------|
| `registry.schema.json` | Validates entries in `registry.json` |

Use these schemas in your editor for autocomplete and validation when editing marketplace files.

## Continue

← Previous: [Extension Architecture](Extension-Architecture)

Next: [Troubleshooting](Troubleshooting) →
