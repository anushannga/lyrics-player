# Numba Ha (Suraganak Wilasa)

Word-by-word Sinhala lyrics for DILU Beats’ Official Lyrics Video MP3. The Mac plays audio while the Arduino UNO’s ST7920 LCD shows lyrics and progressive dots on held endings using the [STREAMLCD 1 sketch](../yanne-kohedo/YanneKohedoLCD/).

Run `python3 player.py` here or use **Play Numba Ha.command** on the Desktop if installed. Use `--mp3 /path/to/file.mp3` to select the matching recording outside Downloads. Press Control+C to stop.

To rebuild, install the repository requirements and cache the faster-whisper `base` and `small` models. Run `python3 tools/align_song.py /path/to/file.mp3`, then `python3 tools/build_display.py`. Vocal timings are recording-derived estimates.
