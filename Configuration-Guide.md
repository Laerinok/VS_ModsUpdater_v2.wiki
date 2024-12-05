## 1. <span style="font-weight: bold;">[ModsUpdater]</span>
- **version**: `2.0.0-dev1`    | Defines the current version of the ModsUpdater. __**DON'T CHANGE IT**__

## 2. <span style="font-weight: bold;">[Logging]</span>
- **log_level**: `INFO`    | Specifies the log level for the application (e.g., `DEBUG`,`INFO`, `WARNING`, `ERROR`,`CRITICAL`). You can adjust the log level information if needed. Default is set to `INFO`.

## 3. <span style="font-weight: bold;">[Options]</span>
- **force_update**: `false`    | If set to `true`, forces the download of the latest version for all mods, even if they are already up to date. Will be useful for downgrading mods to an anterior version of the game.
- **disable_mod_dev**: `false`    | If `true`, disables updates for development or prerelease mods.
- **auto_update**: `true`    | If `true`, automatically updates mods.
- **max_workers**: `4`    | Sets the number of concurrent workers (default `4`). The more you have, the more tasks the program can perform simultaneously. WARNING: a number that is too high may overload your system. Ideally, count 1 per processor core. For high-end setups, you can increase it a bit, but I have limited it to 3 times the number of cores at most.

## 4. <span style="font-weight: bold;">[Backup_Mods]</span>
- **backup_folder**: `backup_mods`    | The folder where mods will be backed up before being updated (default `backup_mods`).
- **max_backups**: `3`    | Maximum number of backups to keep (default `3`).

## 5. <span style="font-weight: bold;">[ModsPath]</span>
- **path**: The path to the mods directory. Use the full path to where mods are located.

## 6. <span style="font-weight: bold;">[Language]</span>
- **language**: `en_US`    | Sets the language for the application (default `en_US`). See available languages in `lang` folder.

## 7. <span style="font-weight: bold;">[Game_Version]</span>
- **version**: `1.20.0-pre`    | Defines the version of the game the mods are intended for (e.g., `1.20.0-pre`). Beware to use the [Semantic Versioning](https://semver.org/). If it is not recognized the latest game version will be used. Leave blank to use the latest game version.

## 8. <span style="font-weight: bold;">[Mod_Exclusion]</span>
- **mods**: List of mods to exclude from the update. Full file name (with extension) separated by commas. (e.g : mods: mod1.zip, mod2.zip, mod3.zip)