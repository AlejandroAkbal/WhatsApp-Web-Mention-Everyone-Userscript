<p align="center">
  <img src=".github/art/icon.png" width="96" height="96" alt="WhatsApp Web Mention Everyone icon" />
</p>

<h1 align="center">WhatsApp Web Mention Everyone</h1>

<p align="center">
  Mention every member in a WhatsApp Web group chat by typing <code>@@</code>.<br />
  A single-file browser userscript that runs locally in your tab with zero runtime network calls.
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/AlejandroAkbal/WhatsApp-Web-Mention-Everyone-Userscript/main/src/main.user.js">
    <img src="https://img.shields.io/badge/Install-main.user.js-16A34A?style=flat-square" alt="Install main.user.js" />
  </a>
  <a href="https://github.com/AlejandroAkbal/WhatsApp-Web-Mention-Everyone-Userscript/blob/main/src/main.user.js">
    <img src="https://img.shields.io/badge/Version-0.1.7-1F2937?style=flat-square" alt="Userscript version 0.1.7" />
  </a>
  <a href="https://github.com/AlejandroAkbal/WhatsApp-Web-Mention-Everyone-Userscript/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/License-AGPL--3.0-2563EB?style=flat-square" alt="License: AGPL-3.0" />
  </a>
  <a href="https://web.whatsapp.com/">
    <img src="https://img.shields.io/badge/Target-web.whatsapp.com-0F766E?style=flat-square" alt="Target: web.whatsapp.com" />
  </a>
</p>

<p align="center">
  <img src=".github/art/preview.png" width="800" alt="Before and after typing @@ in WhatsApp Web to auto-mention every group chat member" />
</p>

## One-click install

1. Install a userscript manager in your browser: [Tampermonkey](https://www.tampermonkey.net/) or [Violentmonkey](https://violentmonkey.github.io/).
2. Open the direct install link: [**Install `main.user.js`**](https://raw.githubusercontent.com/AlejandroAkbal/WhatsApp-Web-Mention-Everyone-Userscript/main/src/main.user.js).
3. Confirm installation in your userscript manager. Both `@downloadURL` and `@updateURL` point to this repository so updates stay automatic.

## Usage

1. Open [WhatsApp Web](https://web.whatsapp.com/) and select a group chat.
2. Wait until the member list finishes loading under the group title in the chat header.
3. Click the message input box and type `@@`.
4. The userscript removes `@@` and inserts `@member` mentions for every other participant in the group header, then leaves the cursor ready for your message before sending.

## How it works

The entire userscript lives in [`src/main.user.js`](src/main.user.js) (123 lines, `@grant none`, `@run-at document-idle`, scoped strictly to `https://web.whatsapp.com/*`):

1. **Rolling 2-character listener:** A `keyup` listener tracks the last two characters typed and triggers `tagEveryone()` as soon as the buffer equals `@@`.
2. **Header extraction:** `extractGroupUsers()` reads `#main > header span[data-testid='selectable-text']`, splits names on `,` (English and most locales) or full-width `，` (Chinese), trims whitespace, and drops the final entry (your own "You" entry).
3. **Accent normalization:** Diacritics are stripped with Unicode NFD normalization (`normalize('NFD').replace(/[\u0300-\u036f]/g, '')`) so WhatsApp Web's mention menu matches accented display names cleanly.
4. **Native mention autocomplete:** For each member, the script deletes the trigger `@@` with two `Backspace` key events, inserts `@<name>`, waits 10 ms, dispatches a `Tab` key event to accept WhatsApp's native mention suggestion, and appends a space.

## Comparison with alternatives

| Approach | Scope and permissions | Account / ban risk | Setup effort |
| :--- | :--- | :--- | :--- |
| **WhatsApp Web Mention Everyone** | `@grant none`, runs only on `web.whatsapp.com/*`, 123 lines of readable JS | Low (uses the open browser tab and standard mention autocomplete) | 1-click userscript install |
| **Browser extensions (Chrome Web Store)** | Often request broad host/storage permissions and ship minified bundles | Low to medium (varies by extension) | Extension install; harder to audit |
| **Unofficial WhatsApp bots (`whatsapp-web.js` / Baileys)** | Full headless client session with external runtime | Higher (automated non-browser protocol sessions) | Node.js server + QR pairing |
| **Manual `@` tagging** | Built in | None | Slow in active groups |

## Privacy and security

- **Zero runtime network access:** The script declares `@grant none` and makes zero `fetch`, `XMLHttpRequest`, or external API calls at runtime (the userscript metadata header includes a static `@icon` favicon URL fetched only by the userscript manager).
- **No message sending:** It only populates the active input box; you review the mentions and press Enter yourself.
- **Single-page match:** Execution is restricted to `https://web.whatsapp.com/*` via the userscript header.

## Known limits

- **WhatsApp Web DOM changes:** Member discovery depends on `#main > header span[data-testid='selectable-text']`, and insertion relies on `document.execCommand('insertText')` plus synthetic `Backspace`/`Tab` events. If WhatsApp Web renames header attributes or changes composer handling, the selector or input routine may need an update.
- **Header subtitle truncation:** Only names present in the chat header subtitle are parsed. In very large groups where WhatsApp Web truncates the subtitle or shows a count instead of member names, not every member will be tagged.
- **Locale separators:** Splitting currently checks for `，` and `,`. Locales that separate header names with a different punctuation mark will raise the single-user error.
- **Focus requirement:** The message box must be the active focused element (`document.activeElement`) when typing `@@`, and you must wait for the member subtitle to appear after opening a chat.

## License

[AGPL-3.0](LICENSE)
