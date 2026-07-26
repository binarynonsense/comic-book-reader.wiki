To change the paths to third-party tools like ffmpeg or rar, so ACBR can find them if they are not in the system's PATH, go to the "Third-Party Executables" section in the Preferences.

<img width="1198" alt="image" src="https://github.com/user-attachments/assets/70f72145-4def-4897-aeee-de5c77b4e869" />

# rar

Creating and modifying CBR files are disabled by default but can be enabled by pointing ACBR to the command-line tool rar from WinRAR.

### Where to download it:

- Windows: https://www.win-rar.com/cmd-shell-mode.html?&L=0
- Linux: use the version from your package manager of choice.

# ffmpeg & ffprobe

If available, the ffmpeg and ffprobe executables are used in the Media Player to increase the number of formats and codecs it's able to reproduce and add additional features like being able to select video and audio tracks or show one of the embedded subtitles (if the file contains any).

### Where to download it:

On Linux the best option is probably to use the version from your package manager of choice, but for anyone looking for static versions for Windows or Linux:

- https://www.ffmpeg.org/
- https://github.com/BtbN/FFmpeg-Builds/releases (I got the ones I tried in my tests from here)

If you download the ones from BtbN, I myself used the non-shared versions named:

- Windows: ffmpeg-master-latest-win64-gpl.zip
- Linux: ffmpeg-master-latest-linux64-gpl.tar.xz

Once decompressed, the folder you have to point ACBR to is the /bin one.
