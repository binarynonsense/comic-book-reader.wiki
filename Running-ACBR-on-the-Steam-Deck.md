# Desktop Mode

The Linux version of ACBR runs without a problem in Steam Deck's **Desktop Mode**, clicking the executable (or the AppImage) starts the program and files open correctly.

![image](https://github.com/binarynonsense/comic-book-reader/assets/8535921/3be94411-62f5-4589-8e60-89985c34069d)

# Steam / Game Mode

> Update: the last version the following seems to work for is [3.3.2](https://github.com/binarynonsense/comic-book-reader/releases/tag/v3.3.2) (although, if my suspicious about the cause are correct, the same problem may have been present even in that and previous versions when trying to open cb7 files, haven't tested it). In later versions of ACBR, probably due to some changes I made on how files are uncompressed, there seems to be a problem running the program in game mode (cbz, cbr and cb7 compressed files will fail to open)... I haven't been able to figure out the exact reason or a fix yet. An alternative solution I haven't tried yet is trying to run the windows version using Proton

But to run it from Steam or in **Gaming Mode** it's not enough to add it as a **Non-Steam Game** in Steam, pointing to the executable. Since version 3.2.6, ACBR can detect when it's running on the Deck and sets things up so Steam chooses the right launch resolution in Gaming Mode to allow the program's window to expand to match the screen's native resolution, but you still also need to add the "**--no-sandbox**" command-line flag to the **launch options** for ACBR to properly work (or it gets stuck after hitting play and never starts).

![acbr_steamdeck_20230829](https://github.com/binarynonsense/comic-book-reader/assets/8535921/6bbfb753-a4b3-4e46-8460-b54072f7af13)

Other programs and games made with Electron seem to have this problem on the Steam Deck, and so far this is the only solution I've found that seems to work. I'll update this wiki page if/when I find a better/simpler one but, in the mean time, I hope this helps in case that, like me, you want to run ACBR on you Steam Deck.