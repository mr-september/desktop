<!--
   - This Source Code Form is subject to the terms of the Mozilla Public
   - License, v. 2.0. If a copy of the MPL was not distributed with this
   - file, You can obtain one at http://mozilla.org/MPL/2.0/.
   -->

# Zen Browser (unofficial fork)

[Zen Browser](https://github.com/zen-browser/desktop) with a few extra features. This is a personal fork, not affiliated with or supported by the Zen project; please report issues with these changes here, not upstream.

## Additions

- **Sidebar media video:** the playing video is shown in the sidebar media card at its own aspect ratio, with the tab list ending above it, and moves to Picture-in-Picture when the window is hidden. Toggle in Settings > Advanced.
- **Essentials as a pop-up:** an essential can open as a pop-up over the current tab, as a live tab rather than a duplicate.
- **One essential view at a time:** opening another essential as a pop-up replaces the one that is open, over the same tab; clicking the icon of an essential that is shown as a pop-up closes it.
- **Tabs opened from a folder stay in it:** a tab opened from a tab in a folder (or subfolder) goes right under that tab, after the tabs it opened before.
- **Closing a tab follows what it opened:** closing the selected tab goes to the oldest tab it opened, then to the tabs opened after it by the same tab, then to that tab; otherwise to the most recently created tab. Toggle in Settings > Tabs.

The branch `custom/daily` carries all of these on top of upstream `dev` (currently Firefox 162.0.1), kept on top of it with each upstream sync.

## Updating

The in-app updater is compiled out (`--disable-updater` in `configs/common/mozconfig`), so there are no update prompts and nothing replaces this build with upstream's. To update, install the next release or pull `custom/daily` and build again.

## Building

Windows installers are attached to the [releases](https://github.com/mr-september/desktop/releases).

To build from source, follow Zen's [building guide](https://docs.zen-browser.app/guides/building) with this repository and the `custom/daily` branch checked out, rather than upstream. Before building, copy Zen's own interface text into the engine with `python scripts/copy_language_pack.py en-US`; without it, menus and shortcuts have no text.

## License

[MPL 2.0](./LICENSE), as upstream.
