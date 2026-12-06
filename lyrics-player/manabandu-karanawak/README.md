# Manabandu Karanawak

Word-by-word Sinhala and English lyrics with progressive dots on held endings for the supplied Yuki Navaratne MP3. Audio plays on the Mac; lyrics display on the Arduino UNO using the [STREAMLCD 1 sketch](../yanne-kohedo/YanneKohedoLCD/).

Run `python3 player.py` here or open **Play Manabandu Karanawak.command** on the Desktop if installed. Use `--mp3 /path/to/file.mp3` for the matching recording outside Downloads. Press Control+C to stop.

To rebuild with the repository dependencies, macOS Georgia Bold and cached faster-whisper `base` and `small` models, run `python3 tools/align_song.py /path/to/file.mp3`, then `python3 tools/build_display.py`. Vocal timings are estimates.
