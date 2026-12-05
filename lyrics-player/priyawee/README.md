# Priyawee

Word-by-word Sinhala lyrics with progressive dots on held endings, timed to the supplied Piyath Rajapakse recording. The Mac plays audio while the Arduino UNO displays lyrics using the [STREAMLCD 1 sketch](../yanne-kohedo/YanneKohedoLCD/).

Run `python3 player.py` from this folder or double-click **Play Priyawee.command** on the Desktop. Use `--mp3 /path/to/file.mp3` if the matching recording is outside Downloads. Press Control+C to stop.

To regenerate frames, install the repository requirements and cache faster-whisper's `base` and `small` models, then run `python3 tools/align_song.py /path/to/file.mp3` and `python3 tools/build_display.py`. Vocal timings are estimates from the recording.
