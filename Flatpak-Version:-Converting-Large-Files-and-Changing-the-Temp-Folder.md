Update: since version 3.18.0, the default temp folder should handle converting large files better but I'll leave this here just in case:

To successfully convert large files using the Flatpak version of ACBR, you may need to change the temporary folder. The Flatpak sandbox's default one is often restricted in size, which can lead to conversion failures when processing large archives.

### How to fix this:

* **Change the path**: In the ACBR Preferences, go to the **Advanced** section and change the "Temp Folder" path to a location on a drive with sufficient free space.
* **Check Permissions**: Make sure the folder you choose is one the Flatpak has permission to write into (one inside your Home folder). If not, you'll need to grant access manually before selecting it. You can do this using [Flatseal](https://flathub.org/en/apps/com.github.tchx84.Flatseal) by adding the folder path under the **Filesystem** section for ACBR.

<img width="1206" alt="image" src="https://github.com/user-attachments/assets/5f76fe79-20a3-461c-a443-2d5260e6131d" />
