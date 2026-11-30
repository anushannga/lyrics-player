# Galana Ganga

Sinhala word cues and progressive sustain dots for the supplied Ravi Jay ft. Charitha Attalage MP3. Audio plays on the Mac; the Arduino UNO shows lyrics using the [STREAMLCD 1 sketch](../yanne-kohedo/YanneKohedoLCD/).

Run `python3 player.py` or use **Play Galana Ganga.command** if installed on the Desktop. Stop with Control+C. Cue times are recording-derived estimates, not listening-certified.

Regenerate with `python3 tools/align_song.py /path/to/recording.mp3` (cached faster-whisper base and small models), then `python3 tools/build_display.py`.
