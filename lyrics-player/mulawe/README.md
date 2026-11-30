# Mulawe

Sinhala word-by-word lyrics and progressive sustain dots for Mihiran’s **Mulawe** featuring Themiya Thejan. Audio plays on the Mac; lyrics appear on an Arduino UNO and ST7920 LCD using the [STREAMLCD 1 sketch](../yanne-kohedo/YanneKohedoLCD/).

Run `python3 player.py` or double-click **Play Mulawe.command** if the Desktop shortcut is installed. Press Control+C to stop. Supply `--mp3 /path/to/file.mp3` if the matching MP3 isn't in Downloads.

To rebuild, run `python3 tools/align_song.py /path/to/file.mp3` with the cached faster-whisper base and small models, then `python3 tools/build_display.py`. Vocal timestamps are recording-derived estimates.
