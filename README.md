# glazewm-zebar

My Windows tiling setup in Catppuccin Mocha colors.

![Mockup of the bar with active and inactive window borders](zebar/mocha-short/resources/preview.png)

- `glazewm/config.yaml`: [GlazeWM](https://github.com/glzr-io/glazewm) config
- `zebar/mocha-short/`: [Zebar](https://github.com/glzr-io/zebar) top bar with workspaces, date and battery
- `zebar/settings.json`: starts `mocha-short` when Zebar launches

## Install

1. Install GlazeWM and Zebar.
2. Back up any existing `%USERPROFILE%\.glzr` folder, then move it out of the way.
3. Clone this repo there: `git clone https://github.com/mkhrvl/glazewm-zebar.git "%USERPROFILE%\.glzr"`
4. Start GlazeWM, which launches Zebar.

## Credits

The `mocha-short` bar is based on [Minbar](https://github.com/fathulfahmy/minbar) by Fathul Fahmy, which builds on Zebar's `glzr-io.starter` widget.

## License

The bar is MIT licensed. See `zebar/mocha-short/LICENSE.md`.
