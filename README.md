# RiffCrawl

[![日本語](images/button-ja.svg)](README.ja.md)

**Open the App: <https://hugesesame.github.io/riffcrawl/>**

A practice player for guitarists who learn songs by ear. Slow a song down without changing its pitch, loop the part you are working on, and make the guitar easier to hear.

![RiffCrawl in Day Mode: a waveform with a loop marked from A to B, playing at half speed](images/day.png)

## Open the App

Go to **<https://hugesesame.github.io/riffcrawl/>** on a computer, tablet or phone. There is nothing to install and no account to create.

You need a song saved as an audio file on your device, such as an MP3, WAV or M4A. RiffCrawl cannot play songs from YouTube, Spotify or other streaming services.

## How to Use

1. **Press Choose a Song** and pick an audio file. On a computer you can also drop the file onto the page.
2. **Drag across the waveform** to choose the part you want to learn. The letters **A** and **B** mark where the loop starts and ends.
3. **Choose a Speed**, such as 50%. The notes keep their original pitch.
4. **Choose a Loop Count**, or press **Endless**.
5. **Press Play.** On a computer, the Space key also plays and pauses.

Press **Help** in the app to read the instructions there. The **JPN** button switches them to Japanese.

### Set a Loop While You Listen

Press **Set A** when the part starts and **Set B** when it ends. On a computer, you can press the **A** and **B** keys instead. To adjust a point, drag its letter on the waveform, or press the **←** and **→** buttons beside its time to move it by 0.05 seconds.

For a short phrase, press **Zoom to Loop** first. It makes the points easier to place.

### Keyboard Shortcuts

| Key | What It Does |
|---|---|
| Space | Play or pause |
| A | Set the start of the loop |
| B | Set the end of the loop |
| R | Restart from A, or from the beginning of the song if there is no loop |

### Save Loops With Names

Set a loop, press **Save Loop**, and give it a name such as Intro, Verse, Solo or Outro. Press a saved name to jump to that part.

- **Change the range:** select the loop, move A or B, then press **Update Range**.
- **Rename or delete:** select the loop, then press **Edit**.

Saved loops stay in your browser and return when you open the same song.

### Back Up or Move Your Settings

**Save JSON** makes a small file with your saved loops, speed, loop count and guitar settings. In Chrome and Edge on a computer, you choose the folder and file name. Safari, Firefox and phones use the browser's own download location.

To use it later or on another device, open the same song, press **Load JSON**, and pick that file. The song itself is not in the file.

Loading a file replaces the loops you have now. RiffCrawl warns you first, and you can press **Save JSON** in that message to keep them.

### Make the Guitar Easier to Hear

| Control | What It Does |
|---|---|
| Guitar Boost | Turns up the range where guitars sit, and turns down deep bass and high cymbals |
| Left / Right | Plays only one side of the recording. Many songs have a guitar on one side |
| Cut Center | Turns down whatever is in the middle, usually the vocals and bass |

These controls do not separate the guitar completely. How much they help depends on how the song was mixed. On a mono recording, only Guitar Boost is available.

### Keep the Screen On

While a song is open, your screen does not turn off by itself, so you can play without touching your device. To save battery, choose **Off** under **Keep Screen On** at the bottom of the page. RiffCrawl remembers your choice.

## Run It on Your Own Computer

You do not need any programming tools.

1. On this GitHub page, press the green **Code** button, then **Download ZIP**.
2. Open the downloaded ZIP file to unpack it. On Windows, right-click it and choose **Extract All**.
3. Open the unpacked folder and double-click **index.html**. RiffCrawl opens in your browser.

The whole app is that one file, so you can move it anywhere you like. It works without an internet connection; only the lettering looks slightly different.

## If Something Goes Wrong

- **The song does not open.** The file may be copy-protected or in a format your browser cannot read. Convert it to MP3 or WAV and try again.
- **There is no sound.** Check the volume of your device and browser tab, then press Pause and Play.
- **There is no Full Screen button.** Some browsers, such as those on iPhone, do not support it.
- **The screen still turns off.** Check that **Keep Screen On** at the bottom of the page is set to **On**. Battery saver can block it, and older browsers do not support it.
- **A very slow speed sounds soft or blurry.** This is normal below about 50%. The pitch is still correct.

## Privacy

Your songs are never uploaded. They are opened and played inside your browser. The page loads one font from Google Fonts and remembers your saved loops, your Day or Night choice and your Keep Screen On choice in your browser. Clearing your browser data removes them, so press **Save JSON** to keep a copy.

## More Screenshots

![RiffCrawl in Night Mode](images/night.png)

<img src="images/phone.png" alt="RiffCrawl on a phone, with the Play button fixed at the bottom" width="320">

## For Developers

Everything is in `index.html`, with no build step and no libraries. Slow playback uses a phase vocoder with phase locking, running in an AudioWorklet. The tone and left/right controls use standard Web Audio nodes.

## License

[MIT](LICENSE)
