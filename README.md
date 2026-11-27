# Daybook

A warm, paper-toned Obsidian theme for people who live in task lists. Tasks are clean rows with hairline dividers, colour-tag bars and a quiet checkbox gutter. Folders and groups read as ruled lists, and boards as notepad-style columns.

## Credits

- **Code:** every line of this theme was written by **Claude Opus 5.5**, an AI model made by Anthropic. The author directed the design, supplied the reference material, and tested it.
- **Inspiration:** the look is inspired by **Do! – Simple To Do List** by **SIMPLERION Co., Ltd.** Daybook is not affiliated with or endorsed by SIMPLERION. It contains none of Do!'s code, images, icons or fonts.
- **Icons:** the pin and repeat icons are from **Lucide** (ISC licence).

![Daybook](screenshot.png)

## Task states

Type these anywhere you write a task (`- [ ]`):

| You type | You get |
|---|---|
| `- [ ]` | open task |
| `- [x]` | done (dimmed and/or struck through; see settings) |
| `- [1]` … `- [6]` | colour tag: red, orange, yellow, green, blue, purple |
| `- [p]` | pinned (pin icon, bold) |
| `- [r]` | repeating (repeat icon) |
| `- [!]` | important |
| `- [/]` | in progress (half-filled) |
| `- [>]` | moved / deferred |
| `- [-]` | cancelled |

Clicking a checkbox turns any state into `[x]`. To change a colour tag, edit the character.

## Groups

- **Bases Kanban** (built into Obsidian 1.15+): columns look like notepad sheets, with the count shown first, e.g. `(3) Doing`.
- **Group callout**: `> [!group] Errands`, optionally with a colour bar: `> [!group|red] Errands`.
- **Kanban plugin**: lanes and cards follow the paper palette.
- Each `##` heading reads as a group title, with an underline.
- **Folders:** the file explorer is a ruled list. Folders are bold and the open note has a dark marker. You can turn this off in settings.

## Settings (with the Style Settings plugin)

- **Light paper:** Peach Cream (default), Original, Loose Leaf, Butter, Mint
- **Dark paper:** Ink (default), Cocoa, Midnight
- **Completed task style:** Dimmed strikethrough, Dimmed, or Strikethrough
- **Colour tag type:** Slim, Wide, or Fill
- **Checkbox:** Round, Square, or Minimal
- **Rows:** hairline rows on/off, gutter line on/off, row height
- **Interface:** underlined text tabs or Obsidian's own tabs; serif note text

Without Style Settings, the theme uses the defaults (Peach Cream / Ink, Slim tags, dimmed strikethrough).

## Notes

- Works on desktop (Mac, Windows, Linux), iPhone, iPad and Android. It was tested in Obsidian 1.15.1 desktop and in Obsidian's phone and tablet layouts.

- Right-to-left text (such as Arabic) is supported: tag bars and the gutter move to the right-hand side.
- No fonts, images or anything else are loaded from the internet. The theme uses your system's sans-serif (Noto Sans / Segoe UI / SF).
- Live preview only adds padding, never vertical margins, per Obsidian's theme guidelines.
- It doesn't use `!important`, so your own snippets can override anything.

## Install manually

Copy `theme.css` and `manifest.json` into `<your vault>/.obsidian/themes/Daybook/`. Then choose **Daybook** in Settings → Appearance → Themes.

## License

MIT. The pin and repeat icons are from Lucide (ISC licence). See `LICENSE`.
