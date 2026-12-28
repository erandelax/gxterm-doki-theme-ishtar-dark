# Ishtar Dark for GXTerm

An unofficial port of the Ishtar Dark color scheme from
[doki-theme for VS Code](https://github.com/doki-theme/doki-theme-vscode)
for the GXTerm SSH client. It colors both the app UI and the terminal.

Not affiliated with or endorsed by the doki-theme project.

For personal use.

## Install

1. Copy the theme into GXTerm's themes folder:

   ```sh
   mkdir -p ~/.config/gxterm/themes
   cp ishtar-dark.toml ~/.config/gxterm/themes/
   ```

2. Pick **Ishtar Dark** in GXTerm's settings, under **Your themes**.

## Differences from the original

- ANSI red and magenta are swapped. The original shows red as pink and magenta
  as red; here errors are red.
- ANSI blue is blue (`#3b8eea`), the shade VS Code shows for bold prompt paths.
  The original's blue is purple.
- The description gold and the blue label are lighter, so they stay readable on
  panels.
- doki-theme defines only six terminal colors. The bright variants come from
  its other colors or are lighter tints.

## License

MIT, see [LICENSE](LICENSE).
