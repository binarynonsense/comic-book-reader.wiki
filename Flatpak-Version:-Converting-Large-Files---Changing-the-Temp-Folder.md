To successfully convert large files using the Flatpak version of ACBR, you may need to change the default temporary folder. The Flatpak sandbox's default one is often restricted in size, which can lead to conversion failures when processing large archives.

### How to fix this:

* **Change the path**: In the ACBR Preferences, go to the **Advanced** section and change the "Temp Folder" path to a location on a drive with sufficient free space.

<img width="1206" height="484" alt="image" src="https://github.com/user-attachments/assets/5f76fe79-20a3-461c-a443-2d5260e6131d" />

* **Grant Permissions (if required)**: If the folder you want does not appear in the selection dialog or you encounter access errors, you may need to grant the app permission to reach that directory. You can do this using [Flatseal](https://flathub.org/en/apps/com.github.tchx84.Flatseal) by adding the folder path under the **Filesystem** section for ACBR.

