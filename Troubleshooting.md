# Troubleshooting

Common issues and how to resolve them.

## `dist/` not found after install

The host does not run `npm run build` for users. If your code-based extension installs but fails to activate, make sure `dist/` (or whatever `main` references) is committed and included in the Git tag. Run `npm run build` locally, commit the output, then re-tag.

## Extension does not activate on command

Activation events use the **full** command ID, while `contributes.commands` and `sigma.commands.registerCommand()` use the **short** ID. A mismatch between these will silently prevent activation.

For example, if `id` is `my-publisher.my-ext` and the command is `run`:

- `activationEvents`: `onCommand:my-publisher.my-ext.run`
- `contributes.commands[].id`: `run`
- `sigma.commands.registerCommand({ id: 'run', ... }, handler)`

## Command not found from the Command Palette

If the palette shows a command but running it throws `Command not found`, check that:

1. The extension activated successfully and called `sigma.commands.registerCommand()` for the same short command ID declared in `contributes.commands`.
2. You rebuilt and reinstalled after changing `dist/`.
3. Command IDs use the short form in both the manifest and `registerCommand()`. The palette executes `{extensionId}.{commandId}`.

## HTTP request denied or host not allowed

If `sigma.http.request()` throws `Access denied: target host is not allowed`:

1. Add the exact origin to the `http` permission `hosts` array in `package.json`.
2. Match the scheme (`http` vs `https`) and port in the allowlist pattern.
3. Reinstall the extension after changing permissions.

Other common HTTP errors:

| Error | Likely cause |
|-------|----------------|
| `permissionDenied: http` | Missing `http` permission object in the manifest |
| Plain `"http"` in permissions rejected | Use the object form: `{ "name": "http", "hosts": [...] }` |
| `Request header "Cookie" is not allowed` | Remove blocked headers (`Cookie`, `Host`, `Content-Length`) |
| `HTTP request failed` | Network error, timeout, or unreachable host |
| Request body exceeds maximum size | Request body is larger than 10 MB |
| JSON parse error after a successful request | Parsing a truncated response body instead of the full `response.body` |

Declare `engines.extensionApi` `>=1.10.0` when using `sigma.http`.

## View layout or sorting does not change

If `sigma.view.setLayout()` or `setSorting()` throws `permissionDenied: view`:

1. Add `"view"` to the `permissions` array in `package.json`.
2. Reinstall the extension after changing permissions.

Remember that `sigma.view` changes global navigator settings for the whole app, not just the current directory. Combine it with `sigma.storage` and `sigma.context.onPathChange()` when you want per-folder behavior.

Declare `engines.extensionApi` `>=1.11.0` when using `sigma.view`.

## `"type": "module"` missing

API extensions that run code are loaded as ESM. If `"type": "module"` is missing from `package.json`, the host cannot import the entry point and the extension will fail at runtime with no clear error. Always include it for code-based `api` extensions. Theme-only API extensions that omit `main` do not need an entry module.

## Schema validation warns on sidebar `url`

If you see a `format: uri` warning for a relative path in `contributes.sidebar[].url`, update the `@sigma-file-manager/api` package. Older schema versions incorrectly required a full URI; the field accepts relative paths like `dist/embed.js`.

## Binary not found at runtime

If `sigma.binary.getPath(id)` returns `null`:

1. Verify the `id` in `package.json > binaries` matches the `id` you pass to `getPath()`.
2. Check that the binary `assets` include an entry for the current platform and architecture.
3. Make sure `integrity` is a valid SHA-256 hash (`sha256:<64-hex-chars>`) matching the exact downloaded file. Re-download and recompute if the upstream release changed.

## Permission denied errors

Every API namespace requires its corresponding permission in `package.json > permissions`. If a call throws a permission error, add the missing permission and reinstall the extension locally.

See the [Manifest Reference](Manifest-Reference#permissions) permissions table for the full mapping.

## `node_modules` inflates the install

Do not commit `node_modules`. Add it to `.gitignore` so it is excluded from the Git tag archive. `@sigma-file-manager/api` is a dev-only dependency — the host provides the runtime.

## Continue

← Previous: [Submitting to the Marketplace](Submitting-to-the-Marketplace)

Next: [Home](Home) →
