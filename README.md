<p align="center">
  <a href="https://mdnotes.veryveryhotdog.com"><img src="assets/icon.png" width="128" alt="mdNotes icon"></a>
</p>

<h1 align="center">mdNotes</h1>

<p align="center">
  <b>Give your Notes app wings.</b><br>
  Markdown shortcuts, <code>/</code> commands, real search and backlinks — inside the Apple Notes you already use.
</p>

<p align="center">
  <a href="https://mdnotes.veryveryhotdog.com"><b>🌐 mdnotes.veryveryhotdog.com</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/sudosoo/mdnotes/releases/latest"><b>⬇︎ Download</b></a>
  &nbsp;·&nbsp;
  <a href="README.ko.md">한국어</a>
</p>

<p align="center">
  <a href="https://github.com/sudosoo/mdnotes/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/sudosoo/mdnotes?label=release&color=1d1d1f"></a>
  <img alt="macOS 14+" src="https://img.shields.io/badge/macOS-14%2B-1d1d1f?logo=apple">
  <img alt="Free" src="https://img.shields.io/badge/price-free-ffd60a">
  <a href="https://github.com/sudosoo/mdnotes/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/sudosoo/mdnotes?style=flat&color=ffd60a"></a>
</p>

---

mdNotes is a small menu bar app for Mac. It adds the writing tools Apple Notes is missing and gets out of the way.
Your notes stay in Apple Notes and iCloud — mdNotes never copies them anywhere or sends them to a server.

See every feature in action at **[mdnotes.veryveryhotdog.com](https://mdnotes.veryveryhotdog.com)**.

## ✨ Features

### Markdown shortcuts
Type a marker at the start of a line, then <kbd>Space</kbd>. It becomes real Notes formatting.

| Type | You get | | Type | You get |
|---|---|---|---|---|
| `# ` | Title | | `**bold**` | **Bold** |
| `## ` | Heading | | `*italic*` | *Italic* |
| `### ` | Subheading | | `~~strike~~` | ~~Strikethrough~~ |
| `[] ` | Checklist | | `==highlight==` | Highlight |
| `[x] ` | Checked item | | `[name](url)` | Link |
| ```` ``` ```` | Monostyled block | | | |
| `> ` | Block quote | | | |
| `--- ` | Divider | | | |

Works with the Korean input source too — `₩₩₩` is read as ```` ``` ````.
Press <kbd>Return</kbd> on an empty line inside a monostyled block to leave it (or <kbd>Delete</kbd> to clear that line's style). On an empty list or checklist item, <kbd>Return</kbd> leaves the list — or, in a nested list, moves up one level. <kbd>Shift</kbd>+<kbd>Space</kbd> never triggers a line style.

### `/` commands
Press <kbd>/</kbd> at the start of a line to pick a style: title, headings, body, checklists, bulleted · dashed · numbered lists, monostyled block, quote, table, divider — and your own templates. Type to narrow the list (`/h2`, `/todo`, Korean names like `/체크` work too), <kbd>Return</kbd> or <kbd>Tab</kbd> to apply.

### 🔍 Search that actually finds your note
<kbd>⌘S</kbd> in Notes, <kbd>⌥⌘M</kbd> from anywhere. Shows only notes that contain **every** word you typed, with the matching line, ranks title matches first and understands Korean initial consonants (ㅎㄱ → 한글). An empty search shows your recent notes. Instant even with thousands of notes.

### 🔗 Backlinks
<kbd>⌘R</kbd> lists every note that links to the one you're reading, with the link text. Type to search within the backlinks.

### 🎨 Format bar
Select text and a floating bar appears: bold, italic, underline, strikethrough, highlight with color picker (purple, pink, orange, mint, blue), bigger / smaller, link, checklist and monostyled.

### 📋 Templates
Save any note (or part of it) as a template and insert it from the menu bar or the `/` menu. Edit, add or delete templates in Markdown from **Templates…** in the menu bar. Placeholders `{{date}}`, `{{time}}`, `{{weekday}}` and `{{datetime}}` are filled in when you insert. Copy from Notes and paste into the template editor — lists, checklists and headings come along as Markdown.

### ⬆︎ Update alerts
With your permission, mdNotes checks for new versions and lets you install them in one click.

### 🧭 Menu bar
Turn mdNotes on or off, open the **Shortcut Guide** for every shortcut in one window, and switch the app between English and 한국어.

## ⬇︎ Install

**Download** — get the latest `.dmg` from the [website](https://mdnotes.veryveryhotdog.com) or [Releases](https://github.com/sudosoo/mdnotes/releases/latest), open it and drag **mdNotes** to Applications.

**Homebrew**

```sh
brew install --cask sudosoo/tap/mdnotes
```

Requires **macOS 14 Sonoma** or later. The app is signed with Developer ID and notarized by Apple.

### Permissions

| Permission | Why | |
|---|---|---|
| Accessibility | Read the marker you typed and press Notes' own formatting menus | Required |
| Automation → Notes | Read note titles and text for search, open the note you pick | Asked on first search |
| Full Disk Access | Read links between notes for backlinks (read-only) | Only for backlinks |

mdNotes only reacts while Notes is in front — except ⌥⌘M, which opens search from any app — and leaves other apps alone.

## 🔒 Privacy

- Your notes stay in Apple Notes. Remove mdNotes and nothing changes.
- No account, no analytics, no tracking. The only network request is the update check.
- Notes' own menu items are pressed instead of synthetic keystrokes, so it keeps working across keyboard layouts and Notes versions — and tells you in the menu bar if something stops working.

## 💬 Feedback

Found a bug or have an idea? [Open an issue](https://github.com/sudosoo/mdnotes/issues).
If mdNotes makes your notes better, a ⭐️ helps others find it.
