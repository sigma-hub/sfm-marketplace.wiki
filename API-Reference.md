# API Reference

Extensions access the runtime through the global `sigma` object after activation.

## Lifecycle

Code-based extensions export `activate(context)` and may optionally export `deactivate()`.

API extensions that run code use standard ESM exports. Manifest-only theme and icon theme extensions can omit the entry module.

### Activation Events

| Event | Description |
|-------|-------------|
| `onStartup` | Runs when the app starts and the extension is enabled |
| `onInstall` | Runs after installation |
| `onUninstall` | Runs before removal |
| `onEnable` | Runs when the extension is enabled |
| `onDisable` | Runs when the extension is disabled |
| `onUpdate` | Runs after an update |
| `onLocaleChange` | Runs when the app UI language changes |
| `onCommand:commandId` | Runs when a specific command triggers activation |

### Activation Context

| Property | Description |
|----------|-------------|
| `extensionId` | Unique extension identifier |
| `extensionPath` | Absolute path to the extension directory |
| `storagePath` | Extension-specific persistent storage directory |
| `activationEvent` | The event that triggered activation |

Most registration methods return a `Disposable`. Disposables are cleaned up automatically when the extension is disabled or uninstalled.

## API Surface

| Namespace | Purpose |
|-----------|---------|
| `sigma.commands` | Register and execute commands |
| `sigma.contextMenu` | Add file browser context menu items |
| `sigma.sidebar` | Add custom sidebar pages |
| `sigma.toolbar` | Add toolbar dropdown actions |
| `sigma.context` | Read navigation state and open external resources |
| `sigma.ui` | Build extension UI and show feedback |
| `sigma.dialog` | Open native file and save dialogs |
| `sigma.fs` | Work with files, extension storage, and scoped directories |
| `sigma.shell` | Run executables and stream process output |
| `sigma.http` | Send HTTP and HTTPS requests to declared hosts |
| `sigma.view` | Read and change navigator layout and sorting |
| `sigma.binary` | Read manifest-managed binary paths and metadata |
| `sigma.settings` | Read and update extension settings |
| `sigma.storage` | Persist arbitrary extension data |
| `sigma.platform` | Detect OS, architecture, and path behavior |
| `sigma.path` | Parse file paths without platform calls |
| `sigma.i18n` | Contribute and use translations |

## Namespace Reference

### `sigma.commands`

Use commands for Command Palette entries and programmatic execution.

| Method | Returns | Notes |
|--------|---------|-------|
| `registerCommand(command, handler)` | `Disposable` | Requires `commands` permission |
| `executeCommand(commandId, ...args)` | `Promise<unknown>` | Can call built-in commands or commands registered by the same extension |
| `getBuiltinCommands()` | `BuiltinCommandInfo[]` | Lists commands exposed by the app |

Command definitions support `id`, `title`, `description`, `icon`, and `shortcut`.

### `sigma.contextMenu`

Adds items to the file browser context menu.

| Method | Returns | Notes |
|--------|---------|-------|
| `registerItem(item, handler)` | `Disposable` | Requires `contextMenu` permission |

The `handler` receives a `ContextMenuContext` object:

| Field | Type | Description |
|-------|------|-------------|
| `selectedEntries[].path` | `string` | Absolute path |
| `selectedEntries[].name` | `string` | File or folder name |
| `selectedEntries[].isDirectory` | `boolean` | Whether the entry is a directory |
| `selectedEntries[].size` | `number?` | Size in bytes |
| `selectedEntries[].extension` | `string?` | File extension |

Context menu items support `group`, `order`, and `when` filters such as `selectionType`, `entryType`, and `fileExtensions`.

### `sigma.sidebar`

Adds pages to the application sidebar.

| Method | Returns | Notes |
|--------|---------|-------|
| `registerPage(page)` | `Disposable` | Requires `sidebar` permission |

Sidebar page fields:

| Field | Description |
|-------|-------------|
| `id` | Unique page identifier within the extension |
| `title` | Sidebar label |
| `icon` | Lucide icon name |
| `order` | Optional sort order |
| `url` | Optional. A `.js` path relative to the extension root (for example `dist/embed.js`) loads as an embed that exports `mount(container, context)` and reaches Sigma APIs through the embed bridge. An `.html` path renders in a sandboxed iframe with an opaque origin: its inline scripts and styles run, but it has no Sigma APIs, no access to the app, and no network. An `https://` or `http://` URL loads that website in a sandboxed iframe; the app's own origin and `*.localhost` hosts are refused |

### `sigma.toolbar`

Adds dropdown menus to the main toolbar.

| Method | Returns | Notes |
|--------|---------|-------|
| `registerDropdown(dropdown, handlers)` | `Disposable` | Requires `toolbar` permission |

Toolbar dropdowns define `items`, and the `handlers` object maps item IDs to click handlers.

### `sigma.context`

Provides read access to the current app state and a small set of convenience helpers.

| Method | Returns | Notes |
|--------|---------|-------|
| `getCurrentPath()` | `string \| null` | Current directory |
| `getSelectedEntries()` | `ExtensionContextEntry[]` | Current file and folder selection |
| `getAppVersion()` | `Promise<string>` | Installed Sigma File Manager version |
| `getDownloadsDir()` | `Promise<string>` | User downloads directory |
| `getPicturesDir()` | `Promise<string>` | User pictures directory |
| `openUrl(url)` | `Promise<void>` | Opens a URL with the system handler. Requires `openUrl` permission |
| `onPathChange(callback)` | `Disposable` | Fires on navigation changes |
| `onSelectionChange(callback)` | `Disposable` | Fires on selection changes |

### `sigma.ui`

Provides feedback APIs and declarative building blocks for extension UI.

| Method | Returns | Notes |
|--------|---------|-------|
| `showNotification(options)` | `void` | Requires `notifications` permission |
| `showDialog(options)` | `Promise<DialogResult>` | Requires `dialogs` permission |
| `copyText(text)` | `Promise<void>` | Requires `clipboard` permission |
| `clipboardWrite(items)` | `Promise<void>` | Writes rich clipboard data. Requires `clipboard` permission |
| `clipboardRead()` | `Promise<ExtensionClipboardSnapshot>` | Reads current clipboard content (files, image, or text). Requires `clipboard` permission |
| `clipboardReadImage()` | `Promise<ExtensionClipboardImagePayload \| null>` | Reads image bytes when the clipboard holds an image. Requires `clipboard` permission |
| `clipboardWriteFiles(paths, operation?)` | `Promise<void>` | Writes file paths to the system clipboard. `operation` is `copy` or `move`. Requires `clipboard` permission |
| `getClipboardSource()` | `Promise<ExtensionClipboardSourceContext>` | Best-effort foreground window metadata when capturing clipboard changes. Requires `clipboard` permission |
| `onClipboardChange(callback)` | `Disposable` | Fires when the app detects a system clipboard change. Requires `clipboard` permission |
| `restoreClipboardImageFromStorage(relativePath)` | `Promise<void>` | Restores a PNG from extension storage to the system clipboard. Requires `clipboard` permission |
| `pathExists(path)` | `Promise<boolean>` | Checks whether an absolute path exists. Requires `clipboard` permission |
| `withProgress(options, task)` | `Promise<T>` | Runs cancellable long-running tasks |
| `createModal(options)` | `ModalHandle` | Creates a dynamic custom modal. Supports `layout: 'form'` (default) or `layout: 'listDetail'` |
| `showModal(options)` | `Promise<Record<string, unknown> \| null>` | Opens a modal and resolves on submit or close |
| `input()` / `select()` / `checkbox()` / `textarea()` | `UIElement` | Form elements for modals |
| `separator()` / `text()` / `image()` / `button()` | `UIElement` | Layout and display elements |
| `alert()` / `previewCard()` / `previewCardSkeleton()` / `skeleton()` | `UIElement` | Status blocks and loading placeholders |
| `renderToolbar(container, elements, onButtonClick?)` | `ToolbarRenderHandle` | Renders a toolbar inside an extension embed page |

See [UI Reference](UI-Reference) for option shapes, modal lifecycle hooks, and usage patterns.

### `sigma.dialog`

Provides native open and save dialogs.

| Method | Returns | Notes |
|--------|---------|-------|
| `openFile(options?)` | `Promise<string \| string[] \| null>` | Requires `dialogs` permission. Options may include `title`, `defaultPath`, `filters`, `multiple`, and `directory` |
| `saveFile(options?)` | `Promise<string \| null>` | Requires `dialogs` permission |

### `sigma.fs`

Provides three different file access models.

#### Core File APIs

These methods work with absolute paths within directories the user has navigated to or selected entries from. The host scopes access to paths the user has interacted with during the current session; arbitrary absolute paths outside that scope will be rejected.

| Method | Returns | Permissions |
|--------|---------|-------------|
| `readFile(path)` | `Promise<Uint8Array>` | `fs.read` |
| `writeFile(path, data)` | `Promise<void>` | `fs.write` |
| `readDir(path)` | `Promise<ExtensionDirEntry[]>` | `fs.read` |
| `exists(path)` | `Promise<boolean>` | `fs.read` |
| `downloadFile(url, path)` | `Promise<void>` | `fs.write` |

#### `sigma.fs.private`

Use this namespace for files stored inside the extension directory.

| Method | Returns | Permissions |
|--------|---------|-------------|
| `readFile(relativePath)` | `Promise<Uint8Array>` | `fs.read` |
| `writeFile(relativePath, data)` | `Promise<void>` | `fs.write` |
| `readDir(relativePath?)` | `Promise<ExtensionDirEntry[]>` | `fs.read` |
| `exists(relativePath)` | `Promise<boolean>` | `fs.read` |
| `resolvePath(relativePath)` | `Promise<string>` | none |

Paths are relative to the extension root and cannot contain `.` or `..` segments.

#### `sigma.fs.storage`

Use this namespace for extension-owned persistent files.

| Method | Returns | Permissions |
|--------|---------|-------------|
| `readFile(relativePath)` | `Promise<Uint8Array>` | `fs.read` |
| `writeFile(relativePath, data)` | `Promise<void>` | `fs.write` |
| `readDir(relativePath?)` | `Promise<ExtensionDirEntry[]>` | `fs.read` |
| `exists(relativePath)` | `Promise<boolean>` | `fs.read` |
| `resolvePath(relativePath)` | `Promise<string>` | none |
| `importFile(sourcePath, targetRelativePath)` | `Promise<string>` | `fs.read` and `fs.write` |
| `deleteFile(relativePath)` | `Promise<void>` | `fs.write` |

This namespace is the best default choice for caches, generated files, and imported user data owned by the extension.

#### `sigma.fs.scoped`

Use this namespace when the extension needs access to user-selected directories outside its own storage.

| Method | Returns | Permissions |
|--------|---------|-------------|
| `requestDirectoryAccess(options?)` | `Promise<{ granted, path?, permissions? }>` | `dialogs` plus `fs.read` and/or `fs.write` |
| `getDirectories()` | `Promise<ExtensionScopedDirectory[]>` | none |
| `readFile(path)` | `Promise<Uint8Array>` | `fs.read` |
| `writeFile(path, data)` | `Promise<void>` | `fs.write` |
| `readDir(path)` | `Promise<ExtensionDirEntry[]>` | `fs.read` |
| `exists(path)` | `Promise<boolean>` | `fs.read` |

`requestDirectoryAccess()` accepts:

| Option | Description |
|--------|-------------|
| `permission` | `read`, `write`, or `readWrite` |
| `title` | Dialog title |
| `defaultPath` | Initial folder shown in the picker |

Use `getDirectories()` to inspect the scoped directories the user has already granted.

### `sigma.shell`

Runs executables and captures output.

| Method | Returns | Permissions |
|--------|---------|-------------|
| `run(commandPath, args?)` | `Promise<{ code, stdout, stderr }>` | `shell` |
| `runWithProgress(commandPath, args, onProgress?)` | `Promise<{ taskId, result, cancel }>` | `shell`. `result` is itself a `Promise<{ code, stdout, stderr }>` that resolves when the process exits. `cancel` is `() => Promise<void>` |
| `renamePartFilesToTs(directory)` | `Promise<number>` | Renames `.mp4.part` files to `.ts` in `directory`; returns how many files were renamed. `shell` |

`runWithProgress()` is the best choice when you need streaming output, cancellation, or UI progress updates.

### `sigma.http`

Sends HTTP and HTTPS requests from the host runtime. Requires the `http` permission with a host allowlist in the manifest. See [Manifest Reference](Manifest-Reference#http-permission).

| Method | Returns | Permissions |
|--------|---------|-------------|
| `request(options)` | `Promise<ExtensionHttpResponse>` | `http` |

#### `request(options)`

| Option | Type | Description |
|--------|------|-------------|
| `url` | `string` | Request URL. Must match a declared host allowlist entry |
| `method` | `ExtensionHttpMethod` | Optional. `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, or `HEAD`. Defaults to `GET` |
| `query` | `Record<string, string \| number \| boolean>` | Optional query parameters merged into the URL |
| `headers` | `Record<string, string>` | Optional request headers. `Cookie`, `Host`, and `Content-Length` are blocked |
| `body` | `string \| Uint8Array` | Optional request body for methods that support one (up to 10 MB) |
| `timeoutMs` | `number` | Optional timeout in milliseconds. Defaults to `30000`, maximum `120000` |

#### `ExtensionHttpResponse`

| Field | Type | Description |
|-------|------|-------------|
| `ok` | `boolean` | `true` when the status code is in the 200-299 range |
| `status` | `number` | HTTP status code |
| `headers` | `Record<string, string>` | Response headers |
| `body` | `Uint8Array` | Raw response body (up to 10 MB) |

Decode text with `new TextDecoder().decode(response.body)` and parse JSON only from the full body. Do not truncate the body before parsing.

Network failures, timeouts, blocked headers, disallowed hosts, oversized request bodies, and redirect targets outside the allowlist throw errors.

The host reads the HTTP host allowlist from the installed extension manifest on every request. Client code cannot override declared hosts at runtime.

#### Example

```ts
const response = await sigma.http.request({
  url: 'https://httpbin.org/get',
  method: 'GET',
  query: { source: 'my-extension' },
  headers: { Accept: 'application/json' },
  timeoutMs: 10_000,
});

if (!response.ok) {
  throw new Error(`Request failed with status ${response.status}`);
}

const payload = JSON.parse(new TextDecoder().decode(response.body));
```

For a full starter that combines HTTP requests with form and list-detail modals, see the [`templates/http-api`](https://github.com/sigma-hub/sfm-extension-template/tree/main/templates/http-api) template.

### `sigma.view`

Reads and updates the file browser layout and sorting settings. Requires the `view` permission.

These methods change the user's navigator settings for the whole app (all tabs and workspaces), not just the current folder. They persist like changes made from the toolbar layout and sort controls.

| Method | Returns | Permissions |
|--------|---------|-------------|
| `getLayout()` | `Promise<'compact-list' \| 'list' \| 'grid'>` | `view` |
| `setLayout(mode)` | `Promise<void>` | `view` |
| `getSorting()` | `Promise<{ by, order }>` | `view` |
| `setSorting(options)` | `Promise<void>` | `view` |

#### Layout modes

| Mode | Description |
|------|-------------|
| `compact-list` | Compact list view |
| `list` | Standard list view |
| `grid` | Grid view |

#### Sort columns

`getSorting()` and `setSorting()` apply to the active layout. Compact-list uses the same sort settings as list view; grid uses separate sort settings.

Supported `by` values: `name`, `size`, `modified`, `created`, `kind`, `items`, `tags`, `links`, `linkStatus`.

`setSorting()` also accepts aliases: `dateModified` (`modified`), `dateCreated` (`created`), and `type` (`kind`).

When you change the sort column without passing `order`, the direction resets to ascending. Pass `order: 'asc'` or `order: 'desc'` to set both fields explicitly.

#### Per-directory preferences example

Combine `sigma.view` with `sigma.storage` and `sigma.context.onPathChange()` to restore layout and sort when entering a folder:

```ts
sigma.context.onPathChange(async (path) => {
  if (!path) return;

  const prefs = await sigma.storage.get<{
    layout: 'list' | 'grid' | 'compact-list';
    sortBy: 'modified' | 'name' | 'kind';
    sortOrder: 'asc' | 'desc';
  }>(`view:${path}`);

  if (!prefs) return;

  await sigma.view.setLayout(prefs.layout);
  await sigma.view.setSorting({ by: prefs.sortBy, order: prefs.sortOrder });
});
```

Declare `engines.extensionApi` `>=1.11.0` when using `sigma.view`.

### `sigma.binary`

Reads binary dependencies declared in the manifest under `package.json > binaries`. The host installs and verifies those binaries during extension installation and update.

| Method | Returns | Permissions |
|--------|---------|-------------|
| `getPath(id)` | `Promise<string \| null>` | `shell` |
| `isInstalled(id)` | `Promise<boolean>` | `shell` |
| `getInfo(id)` | `Promise<BinaryInfo \| null>` | `shell` |

Declare binaries in the manifest, not in extension code. See [Manifest Reference](Manifest-Reference) for the `binaries` schema.

`getPath()` resolves the installed executable path for a declared binary ID.

`getInfo()` returns `BinaryInfo`, which includes metadata such as the installed path, pinned version, source download URL, and latest-known version information shown in the app.

### `sigma.runtime`

| Method | Returns | Permissions |
|--------|---------|---------------|
| `isExtensionInstallCancelledError(error)` | `boolean` | (none) |

### `sigma.settings`

Reads and writes settings declared in the manifest under `contributes.configuration`.

| Method | Returns | Notes |
|--------|---------|-------|
| `get(key)` | `Promise<T \| undefined>` | Reads a single setting |
| `set(key, value)` | `Promise<void>` | Persists a value |
| `getAll()` | `Promise<Record<string, unknown>>` | Returns all extension settings |
| `reset(key)` | `Promise<void>` | Restores the default value |
| `onChange(key, callback)` | `Disposable` | Callback receives `(newValue, oldValue)`. Fires when the setting changes |

### `sigma.storage`

Stores arbitrary structured values between sessions.

| Method | Returns | Notes |
|--------|---------|-------|
| `get(key)` | `Promise<T \| undefined>` | Reads a stored value |
| `set(key, value)` | `Promise<void>` | Persists a stored value |
| `remove(key)` | `Promise<void>` | Deletes a stored value |

Use `sigma.storage` for lightweight structured state. Use `sigma.fs.storage` for files.

### `sigma.platform`

Exposes platform and path helpers.

| Property or Method | Description |
|--------------------|-------------|
| `os` | `windows`, `macos`, or `linux` |
| `arch` | `x64` or `arm64` |
| `pathSeparator` | Platform path separator |
| `isWindows` | Convenience boolean |
| `isMacos` | Convenience boolean |
| `isLinux` | Convenience boolean |
| `joinPath(...segments)` | Joins path segments using the current platform rules |

### `sigma.path`

Pure string utilities for parsing file paths. These do not require platform calls and work identically on all platforms by normalizing separators internally. The Unix root behaves like Node's `path.posix`.

| Method | Returns | Notes |
|--------|---------|-------|
| `dirname(filePath)` | `string` | Parent directory path. Unix root (`/`) returns `/`. Windows drive roots (`C:/`, `C:`) return `.` |
| `basename(filePath, suffix?)` | `string` | File name with optional suffix removal. Unix root and Windows drive roots return `''` |
| `extname(filePath)` | `string` | File extension including the dot |

### `sigma.i18n`

Extensions contribute translations merged into the app i18n. No separate i18n library is required in the extension.

| Method | Returns | Notes |
|--------|---------|-------|
| `t(key, params?)` | `string` | Translates app-wide keys (e.g. `extensions.loadingExtension`) |
| `mergeMessages(messages)` | `void` | Merges `{ locale: { key: value } }` at runtime |
| `mergeFromPath(basePath)` | `Promise<void>` | Loads `basePath/{locale}.json` for each app locale |
| `extensionT(key, params?, fallback?)` | `string` | Extension keys (auto-namespaced). Returns `fallback` when missing, otherwise the original `key` |
| `formatMessage(template, params?)` | `string` | Replaces `{name}` placeholders in a string template |

**Recommended pattern** — merge every locale from the extension root and alias `extensionT`:

```ts
const t = sigma.i18n.extensionT;

export async function activate() {
  await sigma.i18n.mergeFromPath('locales');
}
```

Then use `t('myKey', { name: 'value' })` for user-visible strings.

**Locale files** (`locales/en.json`, `locales/de.json`, …): same keys across files; load with `mergeFromPath('locales')` during `activate`.

**Inline messages** (no JSON files):

```js
sigma.i18n.mergeMessages({
  en: { loading: 'Loading...', openWebsite: 'Open website' },
  de: { loading: 'Laden...', openWebsite: 'Website öffnen' },
});
```

## Runtime Model

Current app builds load API extensions in an isolated worker and load extension page embeds in a sandboxed iframe bridge. Use Sigma APIs instead of direct browser globals for clipboard, storage, dialogs, and app integration.

Starting with SFM 2.3.0, neither the worker nor an embed has direct network access: `fetch`, `XMLHttpRequest`, WebSocket and remote scripts are blocked. Use `sigma.http.request()` with a declared `http` permission instead. Embeds can still load remote images, fonts and stylesheets. `.html` sidebar pages run in an opaque-origin sandbox without network access.

### Extension API version

The host exposes an extension API version that matches the published [`@sigma-file-manager/api`](https://www.npmjs.com/package/@sigma-file-manager/api) package (for example `1.11.0`). Extensions can declare an optional `engines.extensionApi` range in the manifest when they depend on newer APIs such as list-detail modals, clipboard read APIs, `sigma.http.request()`, `sigma.view`, and related types. See [Manifest Reference](Manifest-Reference#engines).

## Continue

← Previous: [Manifest Reference](Manifest-Reference)

Next: [UI Reference](UI-Reference) →
