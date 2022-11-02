### Plugin Docker didn't appear!

If the `SD Plugin` docked window doesn't appear and isn't present under `Settings > Dockers`, follow steps 1 to 4 from [Enabling the plugin](https://github.com/Interpause/auto-sd-paint-ext/wiki/Install-Guide#enabling-the-plugin). `Stable Diffusion Plugin` will likely be greyed out. [Submit an issue](https://github.com/Interpause/auto-sd-paint-ext/issues) with the error message that is shown when hovering over it.

If `Stable Diffusion Plugin` is not present, ensure you followed [Install the plugin](https://github.com/Interpause/auto-sd-paint-ext/wiki/Install-Guide#install-the-plugin) closely.

### Others

- If you used the symlink install, do check you didn't rename/move the repository or otherwise cause the symlink to become invalid.
- Are you running the modified backend? Do note the plugin isn't compatible with the backend of other plugins or the incomplete official API.
- Delete `krita_diff_plugin.ini` and `krita_diff_plugin_scripts.ini` from `%APPDATA%\krita` (on Windows) or `~/.config/krita` (on Linux) if the plugin is unable to start.
- If the plugin is able to start but doesn't function as expected, try `Restore Defaults` under the Config tab.