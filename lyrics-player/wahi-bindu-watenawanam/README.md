# Wahi Bindu Watenawanam

Word-by-word Sinhala lyrics with progressive dots on held endings, timed to Dinesh Gamage’s Official Music Video MP3. The Mac plays audio while the Arduino UNO displays lyrics using the [STREAMLCD 1 sketch](../yanne-kohedo/YanneKohedoLCD/).

Run `python3 player.py` in this folder or double-click **Play Wahi Bindu Watenawanam.command** on the Desktop if installed. Use `--mp3 /path/to/file.mp3` for the matching recording outside Downloads. Stop with Control+C.

With the repository dependencies and cached faster-whisper `base` and `small` models, rebuild using `python3 tools/align_song.py /path/to/file.mp3` followed by `python3 tools/build_display.py`. Vocal timing is estimated from the recording.
