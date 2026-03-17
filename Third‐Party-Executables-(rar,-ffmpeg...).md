# Third-Party Executables Preferences

To change the paths to third-party tools like ffmpeg or rar, so ACBR can find them, go to the "Third-Party Executables" section in the Preferences.

<img width="1198" alt="image" src="https://github.com/user-attachments/assets/70f72145-4def-4897-aeee-de5c77b4e869" />

# FFmpeg & ffprobe

If available, the ffmpeg and ffprobe executables are used in the Media Player to increase the number of formats and codecs it's able to reproduce and add additional features like video and audio tracks selection or embedded subtitles extraction.

## Where to download it:

On Linux the best option is probably use the version from your package manager of choice, but for anyone looking for static versions for Windows or Linux, I've personally used:

- https://www.ffmpeg.org/
- https://github.com/BtbN/FFmpeg-Builds/releases

If you download the ones from BtbN, I myself used the non-shared versions (the ones that don't have "shared" in the name):

- Windows: ffmpeg-master-latest-win64-gpl.zip
- Linux: ffmpeg-master-latest-linux64-gpl.tar.xz

Once decompressed the folder you have to point ACBR to is the /bin one.
