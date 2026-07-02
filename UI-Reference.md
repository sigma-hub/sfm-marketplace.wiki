# UI Reference

Use `sigma.ui` to show feedback and build lightweight extension interfaces.

## Clipboard

All clipboard APIs require the `clipboard` permission.

### Plain text

`sigma.ui.copyText(text)`

- Copies plain text to the system clipboard.

### Rich clipboard

`sigma.ui.clipboardWrite(items)`

- `items` is an array of maps from MIME type string to `Uint8Array` payload. Supported types include `text/plain`, `text/html` (optionally with `text/plain` as fallback), and `image/png`. The implementation writes the first supported representation it finds in order (image/png, then text/html, then text/plain).

### Read clipboard

`sigma.ui.clipboardRead()`

- Returns an `ExtensionClipboardSnapshot` with `type` (`text`, `image`, `files`, or `empty`), a change token, fingerprint, preview text, and optional `text`, `image`, or `files` fields.
- Priority when reading: files, then image, then plain text.

`sigma.ui.clipboardReadImage()`

- Returns PNG bytes and metadata when the clipboard holds an image, otherwise `null`.

`sigma.ui.clipboardWriteFiles(paths, operation?)`

- Writes file paths to the system clipboard. `operation` is `copy` (default) or `move`.

`sigma.ui.restoreClipboardImageFromStorage(relativePath)`

- Restores a PNG stored under `sigma.fs.storage` to the system clipboard.

`sigma.ui.pathExists(path)`

- Checks whether an absolute path still exists on disk.

### Clipboard change events

`sigma.ui.onClipboardChange(callback)`

- Subscribes to system clipboard changes detected by the host. Returns a `Disposable`.
- Use this to refresh extension UI when the user copies content in another app.

### Source attribution

`sigma.ui.getClipboardSource()`

- Returns best-effort metadata about the foreground window when you sample the clipboard (for example window title, process name, and icon).
- Source attribution is most reliable on Windows.

## Notifications

### Signature

`sigma.ui.showNotification(options)`

### Options

| Field | Description |
|-------|-------------|
| `title` | Required notification title |
| `subtitle` | Optional secondary text |
| `description` | Optional body text |
| `type` | `info`, `success`, `warning`, or `error` |
| `duration` | Optional duration in milliseconds |

### Notes

- Requires the `notifications` permission.
- Best used for short success, warning, and error feedback.

## Dialogs

### Signature

`sigma.ui.showDialog(options)`

### Options

| Field | Description |
|-------|-------------|
| `title` | Dialog title |
| `message` | Main message |
| `type` | `info`, `confirm`, or `prompt` |
| `confirmText` | Confirm button label |
| `cancelText` | Cancel button label |
| `defaultValue` | Default prompt value |

### Return

Returns `Promise<{ confirmed: boolean, value?: string }>`

### Notes

- Requires the `dialogs` permission.
- Use `prompt` when you need a single string input.

## Progress

### Signature

`sigma.ui.withProgress(options, task)`

### Options

| Field | Description |
|-------|-------------|
| `subtitle` | Progress title text |
| `location` | `notification` or `statusBar` |
| `cancellable` | Whether the user can cancel the task |

### Task Utilities

The task receives:

| Value | Description |
|-------|-------------|
| `progress.report(...)` | Updates visible progress |
| `token.isCancellationRequested` | Indicates cancellation |
| `token.onCancellationRequested(...)` | Registers a cancellation listener |

`progress.report(...)` supports:

| Field | Description |
|-------|-------------|
| `subtitle` | Current step label |
| `description` | Additional details |
| `increment` | Incremental progress value |
| `value` | Absolute progress value |

## Custom Modals

### Quick Modal

`const result = await sigma.ui.showModal(options)`

Returns `Promise<Record<string, unknown> | null>`. Resolves with form values on submit, or `null` when the user closes the modal. Use this when you only need to collect values and don't need live event hooks.

### Full Modal

`const modal = sigma.ui.createModal(options)`

### Layouts

| Layout | Description |
|--------|-------------|
| `form` | Default. Renders `content` as a vertical form |
| `listDetail` | Two-pane list + detail view. Opens in the command palette when launched from a command, or as a standalone modal otherwise |

List-detail modals are useful for searchable histories, pickers, and any UI where the user selects an item and inspects details beside the list.

### Options

| Field | Description |
|-------|-------------|
| `title` | Modal title |
| `commandTitle` | Optional command label shown in the header when opened from the command palette |
| `width` | Optional modal width |
| `layout` | `form` (default) or `listDetail` |
| `content` | Array of `UIElement` values for form layout |
| `listDetail` | Initial `ListDetailState` for list-detail layout |
| `buttons` | Optional custom action buttons |

#### `ListDetailState`

| Field | Description |
|-------|-------------|
| `items` | List entries (`id`, `title`, optional `subtitle`, `thumbnailUrl`, `icon`, `badge`, `pinned`) |
| `selectedItemId` | Currently selected item ID, or `null` |
| `searchQuery` | Current search text |
| `searchPlaceholder` | Optional search field placeholder |
| `filterValue` | Current filter value |
| `filterOptions` | Filter dropdown options |
| `detail` | Preview payload (`type`, optional `text`, `imageUrl`, `imageStoragePath`, or `filePaths`) |
| `detailFields` | Metadata rows (`label`, `value`, optional `iconUrl` or `systemIconPath`) |
| `listGroupLabels` | Optional group headings such as pinned vs recent |
| `emptyListTitle` / `emptyListDescription` | Empty list copy |
| `emptyDetailTitle` / `emptyDetailDescription` | Empty detail panel copy |

Each button supports:

| Field | Description |
|-------|-------------|
| `id` | Unique button identifier |
| `label` | Button label |
| `variant` | Optional `primary`, `secondary`, or `danger` |
| `shortcut` | Optional keyboard shortcut: `{ key, modifiers? }` where modifiers can include `ctrl`, `shift`, `alt`, `meta` |

### Modal Handle

| Method | Description |
|--------|-------------|
| `onSubmit(callback)` | Called when a modal action button submits. The callback receives `(values, buttonId)` and may return `false` to keep the modal open |
| `onClose(callback)` | Called when the modal closes |
| `onValueChange(callback)` | Called when a field value changes (form layout) |
| `onSelectionChange(callback)` | Called when the selected list item changes (list-detail layout). Update detail state with `setListDetail()` inside the callback |
| `onSearchChange(callback)` | Called when the search field changes (list-detail layout) |
| `onFilterChange(callback)` | Called when the filter value changes (list-detail layout) |
| `close()` | Closes the modal programmatically |
| `updateElement(id, updates)` | Updates a single form element (form layout) |
| `setContent(content, options?)` | Replaces the modal content (form layout). Pass `{ preserveValues: false }` to reset field values instead of merging by element ID |
| `setButtons(buttons)` | Replaces the modal action buttons. May return a `Promise` in worker-hosted extensions |
| `setListDetail(updates)` | Merges partial list-detail state updates (list-detail layout). May return a `Promise` in worker-hosted extensions |
| `getListDetail()` | Returns the current list-detail state (list-detail layout) |
| `getValues()` | Returns the current form values, or list-detail values (`selectedItemId`, `searchQuery`, `filterValue`) |

### Important Behavior

- `onValueChange()` is useful for dependent fields and live validation.
- `setContent()` preserves matching existing field values by default. Pass `{ preserveValues: false }` when rebuilding the entire form and you want fresh default values.
- For list-detail modals, the host does not pre-update selection before your `onSelectionChange` callback runs. Call `setListDetail()` to apply selection, preview, metadata, and button labels together.
- Button `shortcut` values are shown in the modal footer and handled while the modal has focus.

### Example (list-detail)

```ts
const modal = sigma.ui.createModal({
  title: 'History',
  commandTitle: 'Open History',
  layout: 'listDetail',
  width: 920,
  listDetail: {
    items: [],
    selectedItemId: null,
    searchQuery: '',
    filterValue: 'all',
    filterOptions: [{ value: 'all', label: 'All' }],
    detail: null,
    detailFields: [],
  },
  buttons: [{ id: 'copy', label: 'Copy', variant: 'primary', shortcut: { key: 'Enter' } }],
});

modal.onSelectionChange(async (itemId) => {
  await modal.setListDetail({
    selectedItemId: itemId,
    detail: { type: 'text', text: 'Example' },
    detailFields: [{ label: 'Type', value: 'Text' }],
  });
});
```

## UI Elements

### Form Elements

| Helper | Purpose |
|--------|---------|
| `sigma.ui.input(...)` | Single-line text input |
| `sigma.ui.select(...)` | Dropdown select |
| `sigma.ui.checkbox(...)` | Boolean toggle |
| `sigma.ui.textarea(...)` | Multi-line text input |

### Layout And Display Elements

| Helper | Purpose |
|--------|---------|
| `sigma.ui.separator()` | Visual divider |
| `sigma.ui.text(...)` | Plain text block |
| `sigma.ui.image(...)` | Image element |
| `sigma.ui.button(...)` | Button element |
| `sigma.ui.alert(...)` | Inline status and warning block |
| `sigma.ui.previewCard(...)` | Media-style preview card |
| `sigma.ui.previewCardSkeleton()` | Loading placeholder for preview cards |
| `sigma.ui.skeleton(...)` | Generic loading placeholder |
| `sigma.ui.renderToolbar(container, elements, onButtonClick?)` | Renders a toolbar inside an extension embed page |

### Common Element Fields

| Field | Description |
|-------|-------------|
| `id` | Stable element identifier |
| `label` | User-facing label |
| `placeholder` | Placeholder text |
| `value` | Initial value |
| `checked` | Initial value for checkboxes |
| `disabled` | Disabled state |

Select elements also support `options`, textareas support `rows`, and buttons support `variant`.

## When To Use Which UI API

| Need | Recommended API |
|------|-----------------|
| Short feedback | `showNotification()` |
| Confirm or prompt | `showDialog()` |
| Long-running task | `withProgress()` |
| Collect form values | `showModal()` |
| Rich multi-field UI with live updates | `createModal()` with `layout: 'form'` |
| Searchable list with detail panel | `createModal()` with `layout: 'listDetail'` |
| Remote API data in a modal | `sigma.http.request()` plus form or list-detail modal |
| React to system clipboard changes | `onClipboardChange()` |

## Continue

← Previous: [API Reference](API-Reference)

Next: [Best Practices](Best-Practices) →
