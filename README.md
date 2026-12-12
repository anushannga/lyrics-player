# Lyrics Player

Arduino UNO + ST7920 128×64 Sinhala LCD lyric players by Pasan Anushanga.
Music plays through a Mac while an Arduino UNO displays Sinhala lyrics over USB.
This repository contains the Arduino lyric player projects listed below.

## Songs
| Song | Source | Display style |
| --- | --- | --- |
| Sellakkaraya | [sellakkaraya](lyrics-player/sellakkaraya/) | Rendered Sinhala pages, smooth transitions, continuous replay |
| Sandawaka Mathaka | [sandawaka-mathaka](lyrics-player/sandawaka-mathaka/) | Stored lyric bitmaps, 30 timed lines, dissolve transitions |
| Sandawathiye | [sandawathiye](lyrics-player/sandawathiye/) | Word reveal, fixed ellipses, music-note animation in the middle solo |
| Mal Peththak | [mal-peththak](lyrics-player/mal-peththak/) | Sinhala/English lyrics with calm letter reveal |
| Aadariye | [aadariye](lyrics-player/aadariye/) | Whole-word reveal, separate hook scenes, progressive sustain dots |
| Adare Wediwela | [adare-wediwela](lyrics-player/adare-wediwela/) | Vocal-aligned word reveal, selected phrase-final sustain dots |
| Aye Me Wage | [aye-me-wage](lyrics-player/aye-me-wage/) | Whole-word reveal with selected progressive sustain dots |
| Bowitiya Mal | [bowitiya-mal](lyrics-player/bowitiya-mal/) | Word reveal, matched repeated verses and selected sustain dots |
| Nura Ananthe | [nura-ananthe](lyrics-player/nura-ananthe/) | Whole-word lyrics and progressive sustain dots |
| Deviyange Bare | [deviyange-bare](lyrics-player/deviyange-bare/) | Word reveal with Su Naga font and selected chorus sustain dots |
| Ithin Maa Numbawa Banda | [ithin-maa-numbawa-banda](lyrics-player/ithin-maa-numbawa-banda/) | ISI Gurulugomi, matched repeated choruses and progressive dots |
| Double Eke | [double-eke](lyrics-player/double-eke/) | Whole-word lyrics with selected sustained endings |
| Dawas Hathak | [dawas-hathak](lyrics-player/dawas-hathak/) | Whole-word lyrics with selected sustained endings |
| Numba Kagedo | [numba-kagedo](lyrics-player/numba-kagedo/) | Whole-word lyrics with selected sustained endings |
| Paata As | [paata-as](lyrics-player/paata-as/) | Whole-word lyrics with selected sustained endings |
| Numba Tharam | [numba-tharam](lyrics-player/numba-tharam/) | Whole-word lyrics with selected sustained endings |
| Kusum Asana | [kusum-asana](lyrics-player/kusum-asana/) | Whole-word Sinhala lyrics, corrected saved timing and sustain dots |
| Bo Mal | [bo-mal](lyrics-player/bo-mal/) | Whole-word Sinhala lyrics, corrected saved timing and sustain dots |
| Nena | [nena](lyrics-player/nena/) | Whole-word Sinhala lyrics, corrected saved timing and sustain dots |
| Yanne Kohedo | [yanne-kohedo](lyrics-player/yanne-kohedo/) | Whole-word Sinhala lyrics, selected vocal-onset corrections and sustain dots |
| Mandaaram Handaawe | [mandaaram-handaawe](lyrics-player/mandaaram-handaawe/) | Whole-word Sinhala lyrics aligned to the Channuka Official Visualiser |
| Sansarini | [sansarini](lyrics-player/sansarini/) | Whole-word Sinhala lyrics with progressive dots on held endings |
| Api Aye Hamuwela | [api-aye-hamuwela](lyrics-player/api-aye-hamuwela/) | Whole-word Sinhala lyrics with progressive dots on held endings |
| Me Hitha Sanasa | [me-hitha-sanasa](lyrics-player/me-hitha-sanasa/) | Whole-word Sinhala lyrics with progressive dots on held endings |
| Kuweni | [kuweni](lyrics-player/kuweni/) | Whole-word Sinhala lyrics with progressive dots on held endings |
| Radhawani | [radhawani](lyrics-player/radhawani/) | Whole-word Sinhala lyrics with progressive dots on held endings |
| Viramayak | [viramayak](lyrics-player/viramayak/) | Whole-word Sinhala lyrics with progressive dots on held endings |
| Nil Denethi | [nil-denethi](lyrics-player/nil-denethi/) | Whole-word Sinhala and English lyrics with progressive dots on held endings |
| Dewaduthiyak | [dewaduthiyak](lyrics-player/dewaduthiyak/) | Whole-word Sinhala lyrics with progressive dots |
| Galana Ganga | [galana-ganga](lyrics-player/galana-ganga/) | Whole-word Sinhala lyrics with progressive dots |
| Pawi Yai | [pawi-yai](lyrics-player/pawi-yai/) | Whole-word Sinhala and English lyrics with progressive dots |
| Mulawe | [mulawe](lyrics-player/mulawe/) | Whole-word Sinhala lyrics with progressive dots |
| Thamarasa | [thamarasa](lyrics-player/thamarasa/) | Whole-word Sinhala lyrics with progressive dots |
| Priyawee | [priyawee](lyrics-player/priyawee/) | Whole-word Sinhala lyrics with progressive dots |
| Wahi Bindu Watenawanam | [wahi-bindu-watenawanam](lyrics-player/wahi-bindu-watenawanam/) | Whole-word Sinhala lyrics with progressive dots |
| Numba Ha | [numba-ha](lyrics-player/numba-ha/) | Whole-word Sinhala lyrics with progressive dots |
| Manabandu Karanawak | [manabandu-karanawak](lyrics-player/manabandu-karanawak/) | Whole-word Sinhala and English lyrics with progressive dots |
| Sanda Nuba Awidin | [sanda-nuba-awidin](lyrics-player/sanda-nuba-awidin/) | Whole-word Sinhala lyrics with progressive dots |
| Dannawada Mawa | [dannawada-mawa](lyrics-player/dannawada-mawa/) | Whole-word Sinhala lyrics with progressive dots |
| Ma Deparak | [ma-deparak](lyrics-player/ma-deparak/) | Whole-word Sinhala lyrics with progressive dots |

## Requirements

- macOS with Python 3 and Xcode Command Line Tools (`clang` and AVFoundation).
- Arduino UNO, ST7920 128×64 LCD in serial mode, and a USB cable.
- Arduino IDE or `arduino-cli`, Arduino AVR Boards, and the U8g2 library.
- Python packages from `requirements.txt`.
- Your local copy of each MP3; audio recordings are not included.

```sh
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

## LCD connections
| ST7920 signal | Arduino UNO |
| --- | --- |
| RS / CS | D10 |
| R/W / SID | D11 / MOSI |
| E / SCLK | D13 / SCK |
| RST | D8 |
| PSB | GND (serial mode) |
| VSS | GND |
| VDD | 5V |

Set the LCD contrast using its contrast circuit. Keep the wiring used by the
sketches. These projects play audio on the Mac, not through an Arduino speaker.

## Run a song

Open the song folder linked above and follow its README. Upload its own Arduino
sketch before running its player; Sandawaka uses a different firmware protocol.
The timing files are tied to the exact MP3 SHA-256 hash to prevent accidental
playback with an incompatible edit of a song. The streaming players accept
`--mp3 /path/to/file.mp3`; Sandawaka accepts the audio path as a positional argument.

`tools/audio_clock.m` is compiled locally when playback first starts. No prebuilt
Mac executables are included. Source paths and launchers are relative to each
song folder. Double-click launchers use `python3` from your PATH; running from an
activated virtual environment in Terminal is the most predictable option.

The saved lyric and timing data are the final project snapshots. Sandawathiye's
vocal timing is locally estimated and has selected manual corrections; it has
not been fully confirmed by listening. `--offset` is for an overall adjustment,
not a replacement for correcting individual word cues.

## Layout

```text
lyrics-player/
  sellakkaraya/
    SellakkarayaLCD/          # Arduino sketch
    player.py                # Mac playback + LCD transport
  sandawaka-mathaka/
    LyricsKaraokeClear/      # Arduino sketch + lyric bitmap header
    play.py                  # Mac playback + LCD cues
  sandawathiye/
    SandawathiyeLCD/          # Arduino sketch
    player.py                # Mac playback + word reveal
  aadariye/
    AadariyeLCD/             # Arduino sketch
    player.py                # Separate hook scenes and sustain dots
  adare-wediwela/
    AdareWediwelaLCD/         # Arduino sketch
    player.py                # Word reveal and selected sustain dots
  aye-me-wage/
    AyeMeWageLCD/            # Arduino sketch
    player.py                # Word reveal and selected sustain dots
  bowitiya-mal/
    BowitiyaMalLCD/          # Arduino sketch
    player.py                # Repeated verses and word timing
  nura-ananthe/
    NuraAnantheLCD/           # Arduino sketch
    player.py                # Whole words and sustain dots
  deviyange-bare/
    DeviyangeBareLCD/        # Arduino sketch
    player.py                # Su Naga word reveal
  ithin-maa-numbawa-banda/
    IthinMaaNumbawaBandaLCD/  # Arduino sketch
    player.py                # Matched repeated choruses
  mal-peththak/
    MalPeththakLCD/           # Arduino sketch
    player.py                # Sinhala/English letter reveal
```

Each song also contains lyrics, timing data, fonts, generated display assets,
source build tools, and a preview image. `SOURCE_SNAPSHOT.json` records the source
file hashes before the portable launchers and sketch-folder layout were prepared.
Recordings, machine binaries, playback logs, and superseded project versions are
excluded. See [NOTICES.md](NOTICES.md) for asset attribution.
