# ASCII Orca Cruise

[中文](README.md) | English

**Let an ASCII orca swim into your DeepSeek Harness.**

Open **Plugins → Installed plugins → ASCII Orca Cruise** and choose **Characters** or **Dots** under **Orca style**. The plugin remembers your choice. The orca swims on the new-session page, then dives and leaves ripples when you send the first message.

![Orca cruising and diving](assets/demo.gif)

[Watch the full recording](assets/demo.mp4) (isolated browser preview)

| Light mode | Dark mode |
| --- | --- |
| ![Light mode](assets/light.png) | ![Dark mode](assets/dark.png) |

The light and dark screenshots are from DeepSeek Harness.

Compatible with DeepSeek Harness `0.2.1-rc.2` and later `0.2.x` releases.

## v0.1.3

Improved the orca’s swimming motion and refined the visuals, with a slight increase in rendering overhead. See the [changelog](CHANGELOG.md).

## Install

In DeepSeek Harness Desktop, open **Plugins → Add plugin** and enter:

```text
github:sherl98/dsh-orca-ocean
```

For Web / CLI:

```sh
dsh plugin --profile web add github:sherl98/dsh-orca-ocean
```

Enable or restart as prompted, then open a new session. Adapts to light and dark mode and respects your system's reduced-motion setting.

To uninstall, remove it from the Plugins page or run `dsh plugin --profile web remove @sherl98/dsh-orca-ocean`.

## Development

After editing `client.template.js` or `mask.json`, run `npm run build` to regenerate the bundled `client.js`. No extra runtime dependencies are needed.

## Thanks

Inspired by [stackedlol/ascii-sharks](https://github.com/stackedlol/ascii-sharks).

## License

[MIT](LICENSE) © 2026 sherl98
