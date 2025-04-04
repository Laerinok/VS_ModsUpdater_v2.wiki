# WORK IN PROGRESS...

Welcome to the **Vintage Story ModsUpdater** wiki!

This tool is designed to make managing your mods for the game Vintage Story a breeze. It helps you easily check for updates, download them (either automatically or when you choose), and keep a tidy list of all the mods you've got installed. By taking care of these tasks for you, ModsUpdater saves you time and makes sure your game stays fresh with your favorite mods.

**Download and Info:**

* **Latest Version:** [Link to the latest release page here]
* **Release Notes:** [Link to the release notes for the latest version here]

**Wiki Table of Contents:**

* [Installation](#1-installation)
* [Configuration](#Configuration)
* [Usage](#usage)
* [Command Line Arguments](#command-line-arguments)
* [Troubleshooting](#troubleshooting)
* [License](#license)

## 1. Installation

This section will guide you on how to install and set up Vintage Story ModsUpdater.

### 1.1 Prerequisites:

* **Operating System:** Binaries are provided for **Windows** and **Linux**.
    * **Windows:** No specific prerequisites are needed.
    * **Linux:** An AppImage should be provided, which should run on most modern Linux distributions. You might need to make the AppImage executable after downloading (see the "Downloading" section).
* **Python (for advanced users/source code):** While pre-built executables are available, if you wish to run the script directly, you will need **Python 3.12** installed. You can download it from [https://www.python.org/downloads/](https://www.python.org/downloads/). If running from source, you might also need to install dependencies using `pip install -r requirements.txt`.

### 1.2 Downloading:

1.  Go to the latest release page (link on the Home Page).
2.  Under the "Assets" section of the release, you will find the available downloads:
    * **Windows:** Look for a `.exe` file (e.g., `VS_ModsUpdater.exe`). Download this file.
    * **Linux:** Look for an `.AppImage` file (e.g., `VS_ModsUpdater.AppImage`). Download this file. After downloading, you might need to make it executable. You can usually do this by opening your terminal, navigating to the directory where you downloaded the file, and running the command:
       ```bash
       chmod +x VS_ModsUpdater.AppImage
       ```
    * **Source Code (for advanced users):** You can also download the source code (usually as a `.zip` or `.tar.gz` file) if you prefer to run the script directly with Python.
3.  Place the downloaded executable (`.exe` or `.AppImage`) in a convenient location on your computer. You might want to create a dedicated folder for it.
4.  If you downloaded the source code, extract it to a folder of your choice.

### 1.3 Initial Configuration:

When you run Vintage Story ModsUpdater for the first time, the application needs to know a few basic things to work correctly. This initial configuration is set up in one of two ways:

1.  **Default Values:** The application has built-in default settings for most options. These defaults are defined within the program. For example:
    ```
    DEFAULT_CONFIG = {
        "ModsUpdater": {"version": __version__},
        "Logging": {"log_level": "DEBUG"},
        "Options": {"exclude_prerelease_mods": "false", "auto_update": "true", "max_workers": str(4), "timeout": str(10)},
        "Backup_Mods": {"backup_folder": "backup_mods", "max_backups": str(3), "modlist_folder": "modlist"},
        "ModsPath": {"path": MODS_PATHS[SYSTEM]},
        "Language": {"language": DEFAULT_LANGUAGE},
        "Game_Version": {"user_game_version": str("")},
        "Mod_Exclusion": {'mods': ""}
    }
    ```
    These default values will be used for the `config.ini` file if it doesn't exist.

2.  **First-Time User Prompts:** During the very first run of the application, if a `config.ini` file is not found, the ModsUpdater will guide you through some essential settings by asking you questions directly in the terminal or command prompt. These prompts include:
    * **Language Choice:** You will be asked to select the language you want to use for the application interface.
    * **Mods Directory:** You will be prompted to enter the full path to your Vintage Story mods folder.
    * **Target Game Version:** You will be asked about the maximum Vintage Story game version you want to consider for mod updates.
    * **Automatic Updates:** You will be asked if you want the application to automatically download mod updates after checking.

After you provide these initial settings, the application will save them to the `config.ini` file in the same directory as the executable or script. Subsequent runs of the application will then load the configuration from this file.

**Modifying the Configuration Later:**

After the initial setup, you can always change these and other settings by directly editing the `config.ini` file with a text editor. The structure and options available in this file will be detailed in the "[Configuration](#configuration)" section of this wiki.

### 1.4 Configuration Migration

As Vintage Story ModsUpdater evolves, the structure and options within the `config.ini` file may be updated to support new features or improvements. To ensure a smooth experience when you update the application, a system for automatic configuration migration is in place.

**How it Works:**

When you run a newer version of Vintage Story Mods Updater for the first time, it will check if your existing `config.ini` file is compatible with the current version's expected format. If it detects an older format, the application will automatically attempt to migrate your settings to the new structure.

**Key Aspects of the Migration Process:**

* **Automatic Attempt:** The migration process is designed to happen automatically in most cases. The application will read your existing settings and try to apply them to the new configuration layout.
* **Preserving Your Settings:** The primary goal of the migration is to retain your previously configured settings as accurately as possible. However, significant changes between versions might occasionally require manual review or adjustment.
* **Handling New Options:** If a new version introduces new configuration options, these will typically be added to your `config.ini` file with their default values. You might want to review these new options and customize them according to your preferences.
* **Backup of Your Old Configuration:** As a safety measure, before attempting any migration, the application will create a backup of your original `config.ini` file. This backup is usually named `config.old` and can be found in the same directory as the application executable or script. This ensures that you can revert to your previous settings if any issues arise.

**What to Do After Updating the Application:**

While the automatic migration is generally reliable, it's still a good idea to:

1.  **Run the Application:** Launch the updated Vintage Story Mods Updater. Observe if it starts without any configuration-related errors.
2.  **Check `config.ini`:** Open your `config.ini` file with a text editor. Look for any new sections or options that might have been added. Verify that your existing settings (like the mods path, backup settings, etc.) are still as you expect them to be.
3.  **Consult Release Notes:** The release notes for each new version often highlight any changes made to the `config.ini` file and may provide specific instructions regarding migration or new options.

**Troubleshooting Migration Issues:**

If you encounter any problems after an update, such as the application not starting, settings appearing incorrect, or unexpected behavior:

1.  **Check the Logs:** The application's log files (depending on your logging level configuration) might contain information about the migration process and any errors encountered.
2.  **Inspect `config.old`:** Open the `config.old` file to see your configuration before the update. You can manually compare it to the new `config.ini` and transfer settings if needed.
3.  **Refer to Documentation:** The wiki (this document!) should contain the most up-to-date information about the `config.ini` file structure and options for the current version.
4.  **Seek Support:** If you are still experiencing issues, don't hesitate to ask for help from the community or the developer.

By understanding how the configuration migration system works, you can approach application updates with more confidence and be prepared to handle any potential adjustments needed to your `config.ini` file.