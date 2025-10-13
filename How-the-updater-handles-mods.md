### How the Updater Handles Different Mod Formats

The Vintage Story Mods Updater is designed to be flexible and supports several ways of organizing your mods. Understanding how it handles each format is key to ensuring your mods are updated correctly.

It is important to note that the **standard behavior for Vintage Story is to load mods directly from `.zip` files**. You do not need to extract them unless you are using a specific tool that requires it.

#### Supported Formats

The updater recognizes three types of mods:

1.  **`.zip` Archives**: This is the most common and standard format for the game. The updater treats each `.zip` file as a single mod.
2.  **`.cs` Files**: Single C# files are treated as minimalist mods. This is often used for small tweaks or patches.
3.  **Directories**: This feature is primarily intended for users of mod managers like **Mod Organizer 2**, which manage mods in individual folders. A directory is identified as a mod if, and only if, it contains a `modinfo.json` file at its root.

#### Update Process by Format

-   **For `.zip` and `.cs` files:**
    When an update is found, the old file (e.g., `MyMod-v1.0.zip`) is deleted and replaced by the new file (e.g., `MyMod-v1.1.zip`). The backup system will save the old file before it is deleted.

-   **For Directories:**
    This is the most important behavior to understand, especially for users of Mod Organizer 2 or those who manage mods manually by extracting them.

    **⚠️ The name of the directory is never changed by the updater.**

    When an update is found for a mod located in a directory (e.g., a folder named `CarryOn`), the process is as follows:
    1.  **Backup**: The entire `CarryOn` directory and its contents are added to the backup `.zip` file.
    2.  **Deletion**: All files and subfolders inside the `CarryOn` directory are deleted. The `CarryOn` directory itself is kept.
    3.  **Installation**: The contents of the newly downloaded mod archive are extracted directly into the now-empty `CarryOn` directory.


    **Why this behavior?**
    This is intentional and crucial for stability. Mod managers like Mod Organizer 2 identify and manage mods based on their folder names (which are often the `modid`). Changing the folder name during an update would cause the manager to see it as a completely new mod, losing all associated settings and metadata. By only updating the *contents* of the folder, we ensure that the mod's identity remains stable.