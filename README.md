# Table Focus

An Obsidian plugin that makes long and wide Markdown tables easier to read, without changing your notes.

Long tables scroll the header and the first columns out of view. Table Focus keeps them in place and lets you open a table on its own in full screen.

![Table Focus demo](docs/demo.gif)

## Features

- **Frozen header rows and left columns** in Reading view. The default is 1 row and 2 columns, and you can change both numbers.
- **Full-screen table.** Open a single table in full screen. The same frozen rows and columns keep working there. It opens at the row you were viewing, updates while open when the note changes, and brings the original table to the same row when you close it.
- **Links and images.** Links in the full-screen table work as in Reading view. Click an image in a table cell to see it enlarged to fit the screen.
- **Cell focus (Click or Hover).** Highlights the focused cell's row and column like Excel Focus Cell, with an outline on the active cell and 5 theme-linked colors (`Accent`, `Blue`, `Green`, `Yellow`, `Red`).
- **Row search.** A search box next to the full-screen button filters the rows of the table.
- **Highlight cells** that contain specific text. Up to three rules, each with a color (red, yellow, green or blue). Header cells are not affected.
- **Optional column width control.** Keep the automatic width, fit the table to the pane, or distribute widths by text length.
- **Edit mode support.** Open the table at the cursor in full screen with a command or the ribbon button. It opens at the cursor's row and column.

Table Focus is display-only. It never modifies your notes. Disable the plugin and everything returns to normal.

## Requirements

- Obsidian 1.15.0 or later (tested on 1.15.0 and 1.15.1).
- Desktop only. Mobile is not supported.

## Installation

### From Obsidian Community plugins

1. Open **Settings → Community plugins → Browse**.
2. Search for **Table Focus**.
3. Click **Install**, then **Enable**.

### Manual

1. Download `main.js`, `manifest.json` and `styles.css` from the [latest release](../../releases/latest).
2. Put them in `<your vault>/.obsidian/plugins/table-focus/`.
3. In Obsidian, open **Settings → Community plugins**, reload the list and enable **Table Focus**.

### With BRAT

Install the [BRAT](https://github.com/TfTHacker/obsidian42-brat) plugin, choose **Add beta plugin** and enter `daisen4/obsidian-table-focus`.

## Usage

- Open a note in Reading view. Tables that are larger than the pane get frozen header rows and left columns.
- Use the full-screen button on a table to see it on its own. Press `Esc` or the close button to return. The original table scrolls to the row you were viewing.
- Click an image in a table cell to enlarge it. Press `Esc`, click outside the image or use the close button to close only the image.
- To enable Excel-style crosshair highlighting, open **Settings → Table Focus → Cell focus** and choose **Click** or **Hover** along with a color preset.
- In edit mode, put the cursor inside a table and run **View the table at the cursor in full screen** from the command palette, or use the ribbon button.

## Limitations

- The always-on freezing works in the Reading view pane only. Embeds, hover previews and canvas cards are not affected.
- Tables that already fit the pane are left alone.
- Desktop only.

## Contributing

Bug reports and pull requests are welcome, with no guarantee of a reply or a merge. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
