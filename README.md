# Classic-Web

An Obsidian theme that turns your vault into an oldschool web page look inside a classic desktop window: silver bevelled chrome, blue title bars, blue underlined links, `border=1` tables and a dotted scrollbar track. Light and dark modes. Only CSS, no fonts or images bundled.

You can view this theme on the Obsidian Community page here: ```https://community.obsidian.md/themes/classic-web```

![Classic-Web in dark and light mode](screenshot-split.png)

| Dark | Light |
|---|---|
| ![Dark mode](screenshot-dark.png) | ![Light mode](screenshot-light.png) |

## Features

- **Window chrome:** silver bevelled sidebars, tab bar, status bar and buttons; the active tab and every `# H1` are navy title bars.
- **Web-page notes:** each note is a white or grey page in a sunken frame, with blue underlined links and etched `<hr>`-style rules under `## H2` headings.
- **Oldschool tables:** raised outer border, sunken cells, cell spacing like `border=1 cellpadding=4`.
- **Bases:** tables match, with raised headers, silver group bars and footer, sunken total cells and a row hover tint. Cards are little windows with a title bar.
- **Infobox callouts:** `> [!info]` callouts float right as small windows.
  - `> [!info|normal]` keeps one inline
  - `> [!info|left]` floats it left
  - any callout can float with `|right` or `|left`
  - a callout that doesn't float starts below a floating one
  - in editing view and narrow windows they sit full width
- **Callout colors:** navy by default, green for tip and success, teal for question, maroon for warning, danger, failure and bug. Their aliases (`hint`, `faq`, `error` and so on) match, and `[!to-do]` / `[!to do]` work like `[!todo]`. Info, question, warning, error and tip callouts get pixel icons on the title bar.
- **Code windows:** code blocks are little windows with an "untitled" title bar and a File / Edit / Search / Help menu bar, in reading and editing view. On desktop the copy button sits in the title bar.
- **Photo frames:** images sit in a square raised frame with a small hard shadow, like a photo on an old homepage.
- **Footnotes:** on Obsidian 1.16, footnote numbers are small square raised buttons.
- **Pixel icons:** each file type in the file list has its own icon (notes, HTML, PDF, images, audio, video, canvas and bases), open folders show an open folder, and the sidebar tabs and ribbon use pixel icons too.
- **Checkboxes:** square boxes with a pixel checkmark, plus pixel icons for `[/]` `[-]` `[>]` `[<]` `[!]` `[?]` `[*]` `[i]`.
- **Controls:** pixel window buttons (Windows and Linux), square sunken toggles (navy when on), round pixel radio buttons, bevelled slider thumbs, bevelled close buttons, square clear buttons with a pixel cross, square colour wells, navy scrollbar thumbs with arrow buttons, red Delete buttons, dotted focus lines on buttons and bevelled `<kbd>` keys.
- **Windows and popups:** dialogs, notices and page previews are small windows with a navy title bar, and tooltips are classic pale yellow (olive in dark mode). On Obsidian 1.16 the date and time picker matches the menus, with bevelled month arrows.
- **Search and Settings:** the find and replace bar (Ctrl+F) is a silver toolbar with bevelled buttons, the search pane has bevelled buttons, and hotkeys in Settings and the command palette are drawn as raised keys. The sort and Filter buttons in the community themes and plugins browser are bevelled too.
- **Graph view:** navy dots on light, teal on dark, with grey link lines.
- **Canvas and new tab:** cards look like little windows, and the controls and new tab buttons are bevelled.
- **Editing view:** tags, highlights, code blocks, `## H2` rules and callout title bars match reading view.
- **Mobile built in:** on iPhone and iPad it squares Obsidian's rounded controls, makes the top bar one sunken panel, scrolls wide tables sideways, and folds Properties until tapped. Desktop is unaffected by these rules.

## Screenshots

**Page preview**

![Hovering over a link shows a page preview window, in light and dark mode](screenshot-hover.png)

**Canvas**

![Canvas cards as small windows, in light and dark mode](screenshot-canvas.png)

**Dialog and notice**

![Delete dialog and a notice, in light and dark mode](screenshot-dialog.png)

**Mobile**

![Classic-Web on a phone, in light and dark mode](screenshot-mobile.png)

## Notes

- **Style Settings:** with the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin you can turn off the file-type icons, the pixel sidebar and ribbon icons, the pixel callout icons, the code windows, the full-width status bar or floating info callouts, and pick raised, thin or no image frames. Without the plugin everything stays on.
- **Accent color:** the theme uses its own navy/blue.
- **Fonts:** No fonts are embedded in this theme.
- **Plugins:** Kanban, Calendar, Tasks, Dataview, Omnisearch, Admonition, Linter, Style Settings, Templater, Hover Editor, Editing Toolbar, Spaced Repetition, Git, File Explorer Note Count, Better Word Count and Dragger are styled to match.
- **Tested and used on:** Desktop Linux Mint, Windows 11 and iOS (iPhone and iPad mini).
    - *macOS and Android should work but haven't been tested.*

## Install

**From Obsidian:** Settings > Appearance > Themes > Manage > search "Classic-Web" > Install and use.

**Manually:** copy `theme.css` and `manifest.json` into `<your vault>/.obsidian/themes/Classic-Web/`, then pick Classic-Web under Settings > Appearance > Themes.

## Credits

Inspired by **[WARMBOOT 88](https://mikuji.itch.io/warmboot-88)** by **Mikuji**, a retro PC sounds and UI kit. Classic-Web's colors follow the kit's "classic" palette. The theme is written from scratch in CSS; no images, sounds or other files from the kit are included. Check out the author if you like this look.

## License

[MIT](LICENSE)
