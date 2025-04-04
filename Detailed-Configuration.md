## 2. Detailed Configuration (config.ini)

The `config.ini` file contains various settings that allow you to customize how Vintage Story Mods Updater operates. This section provides a detailed explanation of each section within the `config.ini` file.

### 2.1 Section `[ModsPath]`

This section defines the crucial path to your Vintage Story mods installation.

* **`path`**: This option specifies the **full path** to the directory where your Vintage Story mods are located on your computer. This is essential for the application to find your installed mods and check for updates.

    **Examples:**

    * **Windows:** `path: C:\Users\<YourUsername>\AppData\Roaming\VintagestoryData\Mods`
    * **Linux:** `path: /home/<your_username>/.vintagestorydata/mods`
    * **macOS:** `path: /Users/<YourUsername>/Library/Application Support/VintagestoryData/Mods`

    **Important:** Ensure that this path is correct for your system. An incorrect path will prevent the application from working properly.

### 2.2 Section `[Game_Version]`

This section allows you to specify the target Vintage Story game version for mod updates.

* **`user_game_version`**: This option defines the **maximum game version** that the Mods Updater will consider when looking for updates.
    * If you set a specific version (e.g., `user_game_version: 1.20.5`), the application will only download mod updates that are compatible with or lower than the specified version. This is useful if you want to stay on a particular version of Vintage Story and avoid downloading mods that might not be compatible with it.
    * If this option is left empty (`user_game_version:`) or set to `None`, the application will download the latest available update for each mod, regardless of the compatible Vintage Story version. **Caution:** This might lead to downloading mods that are not compatible with your current game version.

    **Recommendation:** It's generally recommended to set this to your current Vintage Story game version if you want to ensure compatibility. Remember to update this setting if you update your game.

### 2.3 Section `[Mod_Exclusion]`

This section allows you to exclude specific mods from update checks and automatic downloads.

* **`mods`**: This option contains a comma and space-separated list of the **filenames** (without the full path) of the mods you want to ignore.

    **Syntax:**

    `mods: mod_a.zip, another_mod.cs, some_old_mod.jar`

    **Example:** To exclude `my_old_mod.zip` and `utility_mod.dll`, you would set the option as:

    `mods: my_old_mod.zip, utility_mod.dll`

    This is useful for mods you no longer want to update or mods that you manage manually.

### 2.4 Section `[Backup_Mods]`

This section controls the mod backup functionality.

* **`backup_folder`**: This option specifies the name of the directory where mod backups will be stored. By default, this folder (`backup_mods`) is created within the same directory as the application. You can also provide a **full path** here if you wish to store backups in a different location on your system.

    **Example:** `backup_folder: D:\VS_Mod_Backups`

* **`max_backups`**: This option defines the maximum number of backup sets to keep. Once this limit is reached, the oldest backups will be automatically deleted when a new backup is created. The value should be an integer (e.g., `max_backups: 5`). Setting this to `0` or a negative value might disable automatic backup deletion (use with caution as it can consume disk space).

* **`modlist_folder`**: This option specifies the name of the directory where the generated mod lists (in PDF and JSON format) will be saved. By default, this folder (`Modlist`) is created within the same directory as the application. You can also provide a **full path** here to save the mod lists elsewhere.

    **Example:** `modlist_folder: ~/Documents/VS_Mod_Lists`

### 2.5 Section `[Options]`

This section contains various general application options.

* **`exclude_prerelease_mods`**: This option determines whether pre-release versions of mods should be considered during update checks.
    * `true`: Pre-release versions will be ignored.
    * `false`: Pre-release versions will be included.
    The default value is `false`.

* **`auto_update`**: This option controls the automatic downloading of mod updates after they are checked.
    * `true`: Available updates will be downloaded automatically.
    * `false`: You will be presented with a list of available updates and will need to confirm each download manually.
    The default value is `true`.

* **`max_workers`**: This option sets the maximum number of threads to use for downloading mods in parallel. Increasing this value can potentially speed up downloads, especially if you have multiple mods to update. However, it may also consume more system resources. **The maximum allowed value for this setting is 10.** The default value is `4`.

* **`timeout`**: This option specifies the timeout in seconds for HTTP requests during update checks and mod downloads. This value determines how long the application will wait for a response from a server before considering the connection as failed. **A typical useful range is between 5 and 30 seconds.** Setting it too low might cause connection errors on slower networks, while setting it too high might make the application wait unnecessarily long if a server is unresponsive. The default value is `10`.

### 2.6 Section `[Language]`

This section configures the language used for the application interface.

* **`language`**: This option specifies the language code to use. The value must correspond to the name of a `.json` file (without the extension) present in the `lang` subdirectory of the application.

    **Supported Languages and Codes (example - list the actual supported languages and their codes):**

    * English (US): `en_US`
    * French: `fr_FR`
    * ... (add other supported languages and codes)

    **To change the application language:** Simply modify the value of the `language` option to the code of your desired language and restart the application. Make sure the corresponding language file exists in the `lang` directory.

### 2.7 Sections `[ModDB]`, `[URLs]`, `[Script_Update_URLs]`, `[User_Agents]`

These sections contain configuration related to the ModDB API, various URLs used by the application (e.g., for checking script updates), and user agent strings for HTTP requests. **Generally, it is not recommended to modify the values in these sections unless you have a specific reason and understand the implications.** These settings are primarily for internal use or advanced configurations. Incorrect modifications in these sections might lead to the application not functioning correctly.