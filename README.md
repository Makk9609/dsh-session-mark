# dsh-session-mark

A plugin for the DeepSeek Harness left session list. It adds a gradient or a
hand-drawn line pattern to a session row so you can tell sessions apart and avoid
opening the wrong one.

English | [中文](README.zh.md)

![Light theme](assets/session-mark-light.png)

![Session menu with the color submenu open](assets/session-mark-menu.png)

![A marked session row](assets/session-mark-row.png)

## Install

```sh
dsh plugin --profile web add github:Makk9609/dsh-session-mark
```

Then restart `dsh web`. You can also install it from the Plugin Manager.

## Usage

Right-click a session → **Session mark** → pick a gradient. The last, blank item
clears the mark.

## Notes

- Eight gradient styles and three hand-drawn line patterns (star, cat, dog);
  light and dark themes.
- Gradient styles tint the row; pattern styles show a small line icon at the
  start. No text, badge, border, or layout change.
- Marks are stored in the browser (`localStorage`), so they survive a reload.
- Only the left session list.

## License

[MITNC-1.0 (MIT + NO CLAUDE)](LICENSE)

Based on the [MITNC-1.0 license](https://github.com/the-shop/mitnc).
