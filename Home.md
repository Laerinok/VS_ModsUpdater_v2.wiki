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

When you run Vintage Story Mods Updater for the first time, the application needs to know a few basic things to work correctly. This initial configuration is set up in one of two ways:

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