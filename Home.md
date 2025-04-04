# WORK IN PROGRESS...

Welcome to the **Vintage Story ModsUpdater** wiki!

This tool is designed to make managing your mods for the game Vintage Story a breeze. It helps you easily check for updates, download them (either automatically or when you choose), and keep a tidy list of all the mods you've got installed. By taking care of these tasks for you, ModsUpdater saves you time and makes sure your game stays fresh with your favorite mods.

**Download and Info:**

* **Latest Version:** [Link to the latest release page here]
* **Release Notes:** [Link to the release notes for the latest version here]

**Wiki Table of Contents:**

* [Installation](https://github.com/Laerinok/VS_ModsUpdater_v2/wiki#1-installation)
* [Configuration](https://github.com/Laerinok/VS_ModsUpdater_v2/wiki/Configuration-Guide)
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

The configuration of Vintage Story ModsUpdater is primarily managed through the `config.ini` file, which will be created in the **same directory** as the executable or the main script upon the first run.

1.  **Location of `config.ini`:**
    * When using the **Windows `.exe`** or the **Linux `.AppImage`**, the `config.ini` file will be created in the **same directory** where you placed the executable when you run the application for the first time.
    * If you are running the script directly with Python, the `config.ini` file will be created in the **same directory** as the main Python script.

2.  **Changing the File Paths:** Once the `config.ini` file has been created, open it with any text editor. You'll want to pay attention to these sections:

    * **`[ModsPath]`:**
        * Find the line that says `path:` and change the value after it to the **full address** of the folder where your Vintage Story mods are installed on your computer.
            * **Example for Windows:** `path: C:\Users\<YourUsername>\AppData\Roaming\VintagestoryData\Mods`
            * **Example for Linux:** `path: ~/.config/vintagestorydata/mods`
    * **`[Backup_Mods]`:**
        * You can change the `backup_folder` value to name the folder where your mod backups will be kept (by default, it's made in the same folder as the app). **You can also put a complete path here if you want to save your backups somewhere else entirely.**
    * **`[ModList]`:** *(Note: Based on your README, this section is called `[Backup_Mods]` and contains `modlist_folder`)*
        * Change the `modlist_folder` value to name the folder where the list of your mods (in PDF and JSON format) will be saved (it's in the app's folder by default). **You can also put a complete path here if you want to save the list in a different spot.**

    Make sure to save the `config.ini` file after you've made your changes.