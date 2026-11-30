# Dewaduthiyak

Word-by-word Sinhala lyrics for the Mihiran feat. Themiya Thejan Official Music Video MP3. Audio plays on the Mac; the ST7920 LCD displays lyrics and reveals three dots on selected held endings.

Reuse the [STREAMLCD 1 sketch](../yanne-kohedo/YanneKohedoLCD/). Run `python3 player.py --port /dev/cu.usbmodem14201` or double-click the installed **Play Dewaduthiyak.command** Desktop shortcut. Use `--mp3 /path/to/file.mp3` for the matching recording outside Downloads. Press Control+C to stop.

To rebuild, install the repository requirements and cache faster-whisper's `base` and `small` models:

```sh
python3 tools/align_song.py /path/to/file.mp3
python3 tools/build_display.py
```

Word timing and sustained vocal lengths are estimates from the recording.
