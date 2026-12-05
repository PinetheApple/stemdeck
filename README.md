<div align="center">

<img src="imgs/stemdeck-svg-assets/stemdeck-logo-stacked.svg" alt="StemDeck" width="515" />

</div>

<br>

<p align="center">
  <b>Drop in a song. Get every instrument on its own track. Practice with them.</b><br>
  <sub>Runs on your own computer: no account, no subscription, and your audio is not uploaded.</sub>
</p>

<p align="center">
  <a href="#run-it"><b>Run it</b></a> &nbsp;·&nbsp;
  <a href="#what-you-can-do">What you can do</a> &nbsp;·&nbsp;
  <a href="#what-this-fork-adds">What this fork adds</a> &nbsp;·&nbsp;
  <a href="#honest-comparison">Honest comparison</a> &nbsp;·&nbsp;
  <a href="#for-developers">For developers</a>
</p>

<p align="center">
  <img src="imgs/screenshot/stemdeck.png" alt="The StemDeck studio: a song split into vocals, drums, bass, guitar, piano and other lanes, with section blocks above the waveforms, the Tempo tab open on the right and the footer transport below" width="100%">
</p>

StemDeck splits a song into up to six stems, vocals, drums, bass, guitar, piano and other, and opens them in a studio where you can mute, solo, slow down, loop, change the key, play along with a click and record yourself over the band. Drop in an audio file or paste a YouTube or SoundCloud link. Separation runs on your own machine, and StemDeck does not upload your audio.

This repository is a fork of [StemDeck](https://github.com/stemdeckapp/stemdeck), the original project. It adds a redesigned desktop layout, setlists and Up Next, Stage mode, song versions, recorded takes and more; see [What this fork adds](#what-this-fork-adds). The fork publishes no releases or container images: you run it from source or build the Docker image yourself.

> **A separation tool, not a downloader.** StemDeck is for processing audio you have the right to use. What you import, and the stems made from it, are saved in your library folder on the machine that runs StemDeck; StemDeck does not upload or share them. See the [Disclaimer](#disclaimer).


<a name="run-it"></a>

## <img src="imgs/readme/download.svg" width="26" align="top" alt=""> Run it

**From source, on Linux or macOS.** You need Python 3.12, `ffmpeg` and [uv](https://github.com/astral-sh/uv); `./run.sh setup` installs `ffmpeg` and uv for you with Homebrew or `apt-get`.

```sh
git clone https://github.com/PinetheApple/stemdeck stemdeck && cd stemdeck
./run.sh setup     # installs ffmpeg + uv, runs uv sync
./run.sh start
```

Open <http://localhost:8000>. `./run.sh start` also serves https on port 8444 with a self-signed certificate it makes once, so a phone on your network can open `https://<computer's address>:8444`. The first separation downloads the separation model (about 170 MB).

**With Docker.** Build the image from this repository and start it:

```sh
docker compose -f build/docker-compose.yml up --build
```

Stems land in `./jobs/` beside the repository. It runs on the CPU as it is; for an NVIDIA GPU on Linux, use the `docker run` line in Build from source.

[Build from source](docs/build-from-source.md) has Windows, AMD GPUs (ROCm), NVIDIA RTX 50 series cards, the `docker run` line and every `run.sh` command. [Configuration](docs/configuration.md) covers serving phones and other computers over https.

<a name="what-you-can-do"></a>

## <img src="imgs/readme/grid.svg" width="26" align="top" alt=""> What you can do

### <img src="imgs/readme/stems.svg" width="22" align="top" alt=""> Split any song

- **Up to six stems** with Meta's open Demucs model: vocals, drums, bass, guitar, piano and other.
- **Lead and backing vocals** as separate lanes, on demand.
- **Files or links:** MP3, WAV, FLAC, OGG, Opus, M4A and MP4, or a YouTube or SoundCloud link. **Add song** in the top bar takes links, files or a whole folder, and lets you review a batch before it is queued.
- **Search without leaving the app:** YouTube songs and playlists, and SoundCloud, with a preview.
- **Pick only what you need** before you extract, and **Extract more stems** later: the new stems are saved as a new version of the song.
- **Whole YouTube playlists** go into an import queue and run one after another.

### <img src="imgs/readme/sliders.svg" width="22" align="top" alt=""> Practice with it

- **Mute or solo** any part, and set each one's volume and EQ on a graph, per lane or on the master.
- **My part:** pick your instrument once, then switch between **Full band**, **Without me** and **Only me**.
- **Slow it down** anywhere from 0.50x to 1.00x without changing the pitch.
- **Loop the hard part** by dragging across the waveform, from a section block, or by typing exact loop times.
- **Change the key**, of the whole song or of one part.
- **Play with a click** that follows the song, with a count-in, a choice of click sounds, any beats per bar and groupings such as 3+2+2. **Constant tempo** keeps a steady grid; **Follow the band** follows the detected beats.
- **Fix the beat grid** when the click drifts: move, add or remove beats and mark the bar lines.
- **Record yourself** over the song: add recording tracks, keep several takes per track, and measure the input latency with **Test latency** in Settings, Recording.

### <img src="imgs/readme/gauge.svg" width="22" align="top" alt=""> Know the song

- **Key, tempo and loudness,** found for you.
- **Sections** such as verse, chorus and solo, detected for you (experimental) or marked by hand, as blocks you can move, resize and loop.
- **Synced lyrics** from LRCLIB, with timing you can fix by tapping along. With an NVIDIA GPU, or an AMD one on Linux, StemDeck can also write them down from the vocals when none are found.
- **Song and artist details** from MusicBrainz, Wikipedia and, optionally, Discogs.

### <img src="imgs/readme/person.svg" width="22" align="top" alt=""> Play a set

- **Setlists and Favorites** in the sidebar, beside Recently played and the import queue.
- **Up Next** queues songs to play after this one; save it as a setlist, or reorder it by dragging.
- **Repeat** in the footer repeats the song or the queue; a setlist plays on to its end, then starts over.
- **Stage mode** (F) fills the screen for playing along: **Play along** shows the beat, sections and mixer, **Sing along** shows the lyrics word by word.

<p align="center">
  <img src="imgs/screenshot/stage.png" alt="Stage mode in the Play along look: the current section in large type, the next section and tempo, the mixer with My part, and the song's section blocks over the waveform" width="100%">
</p>

### <img src="imgs/readme/export.svg" width="22" align="top" alt=""> Keep and share

- **Export** what you hear as WAV, MP3, FLAC or OGG, every part as a `.zip`, only the looped part, or, when the song came with a video, an MP4 with the original picture. Add the click or a count-in, and master the mix to a loudness target if you like.
- **Export for Another Player** packs stems, beats, lyrics and the mix into one [song bundle](docs/song-bundle.md).
- **Browse library** (Ctrl K): sort by date added, title, artist, length, tempo, key or your own drag order (My order), filter by favorites, tempo or major and minor keys, show a grid or a list, and select several songs to change them together.
- **A library** with colored folders, tags you can search by (`#tag`), favorites, and a Trash that only deletes when you empty it.

<p align="center">
  <img src="imgs/screenshot/library.png" alt="Browse library as a grid of songs, with Favorites, setlists and folders on the left and search, sort, filter and Select along the top" width="100%">
</p>

### <img src="imgs/readme/eye.svg" width="22" align="top" alt=""> It explains itself

Click **Guide** in the top bar and point at anything. Every button, lane control and number says what it does, in plain words. While Guide is on, clicks explain instead of acting, so nothing happens by accident.

### <img src="imgs/readme/phone.svg" width="22" align="top" alt=""> On your phone too

Turn on **Make StemDeck available on your network** in Settings and scan the QR code. Your phone opens your library and mixer over your own Wi-Fi, with speed, key and Repeat controls. No app store, no cloud.

<p align="center">
  <img src="imgs/screenshot/phone.png" alt="StemDeck on a phone: the open song with play, Repeat, speed and key controls above the stem mixer" width="300">
</p>

### <img src="imgs/readme/zap.svg" width="22" align="top" alt=""> Make it yours

**Settings, Appearance** offers three color themes, seven fonts, and a cover colour wash that tints the studio with the colours of the song's cover. The interface is in 11 languages:

<p align="center">
  <sub>English · Deutsch · Español · Français · Bahasa Indonesia · 日本語 · 한국어 · Polski · Português (Brasil) · Português (Portugal) · 简体中文</sub>
</p>


<a name="what-this-fork-adds"></a>

## <img src="imgs/readme/link.svg" width="26" align="top" alt=""> What this fork adds

Changes since the fork from StemDeck 0.20.0:

- **A redesigned desktop layout:** a top bar with Add song, Guide, Alerts and Settings in place of the icon rail; a collapsible sidebar with Browse library, Importing, Favorites, Setlists and Recently played, and the Trash at its foot; resizable columns; stem lanes with their controls in the lane headers; a footer with the transport, Record, and a practice group of Repeat, Loop, Speed, Key, Click and Count-in; song tools in tabs (Lyrics, Up Next, Tempo, EQ, Details, with More for tabs that do not fit).
- **Browse library** with sort, filter, My order (kept on the server, so every device using it sees the same order), grid and list views, multi-select, one song menu everywhere with right-click and Undo, and the import queue as a view with details for failed imports.
- **Batch import:** review a set of links, files or a folder before queuing them.
- **Setlists, Up Next and Repeat,** including setlists made from folders and folders made from setlists.
- **Previous and Next** through play history, and **Back** and **Forward** (Alt ← and Alt →) through the songs you looked at.
- **Stage mode** with Play along and Sing along looks.
- **My part,** and section blocks over the lanes that you can loop from; exact loop times now sit in the Loop options.
- **Song versions** and **Extract more stems**, using the audio the song was separated from.
- **Recorded takes** on recording tracks, mixed into exports, and takes filmed with a camera and exported as MP4.
- **A constant-tempo beat grid** with a follow-the-band mode, tempo tools and click sounds.
- **A graph EQ** per lane and on the master, with suggested settings, and loudness-target mastering for mix and video exports.
- **Song bundle export** for other players, and MP3 stem storage as an option.
- **Lyrics transcribed on demand** for songs that have none, and lyrics you can edit.
- **A speed fader** from 0.50x to 1.00x with an exact-speed box, and media keys and OS media controls.
- **Settings with Appearance:** themes, fonts and a cover colour wash.
- **https by default in `run.sh`**, with a certificate made once and then reused.


<a name="honest-comparison"></a>

## <img src="imgs/readme/check.svg" width="26" align="top" alt=""> Honest comparison

StemDeck is not trying to beat the commercial stem-separation services. It covers the core well and stops there. This table is here so you can choose knowingly rather than find the gaps later.

| | StemDeck | Moises, LALAL.AI and similar |
|---|---|---|
| **Price** | Free and open source | Usually freemium, with credits or a subscription for regular use |
| **Where it runs** | On your own machine | Usually in the cloud, so your audio is uploaded |
| **Account** | None | Usually required |
| **Internet** | For links, the first model download, update checks, and song details and lyrics | Usually needed to process audio |
| **Privacy** | Your audio is not uploaded; song names are looked up for details and lyrics | Processed on their servers, under their own retention policy |
| **Separation model** | Demucs `htdemucs_6s`, open source from Meta | Their own models, which may give better results |
| **Stems** | 6, plus lead and backing vocals | Varies; some offer more instruments |
| **Speed** | Depends on your hardware: fast on a GPU, slow on a CPU | Fast on any hardware |
| **Many songs at once** | An import queue and whole playlists, run one after another | Varies by service and plan |
| **Phone** | Your phone opens StemDeck over your own Wi-Fi; no app store app | Some offer mobile apps |
| **Practice tools** | Speed, key change, loops, click track with count-in, synced lyrics, recording; no chord detection | Varies by product; often chords and more |
| **Setup** | Run from source or build the Docker image yourself; no installer | Install an app or open a website |
| **Source code** | Open source, forkable, self-hostable | Closed |

If you need the best quality, speed on any machine, an installer or a store-bought phone app, the commercial products are worth the money. If you want stems for practice and study, keep your audio private, and like software with no strings attached, StemDeck is enough.


<a name="for-developers"></a>

## <img src="imgs/readme/wrench.svg" width="26" align="top" alt=""> For developers

| Page | What it covers |
|---|---|
| **[Build from source](docs/build-from-source.md)** | A web server on any platform, Docker, and the macOS app |
| **[Configuration](docs/configuration.md)** | Environment variables, and serving other devices over https |
| **[HTTP API](docs/api.md)** | The endpoints the web app uses |
| **[Recorded takes](docs/takes.md)** | How takes are stored, timed and served |
| **[Song bundle](docs/song-bundle.md)** | The format of Export for Another Player |
| **[How it works](docs/how-it-works.md)** | Where your data goes, logs, the registry and other internals |
| **[Troubleshooting](docs/troubleshooting.md)** | Common problems, and what lives where on disk |
| **[Model licenses](docs/models.md)** | Where each machine-learning model's license comes from |
| **[Contributing](CONTRIBUTING.md)** | How changes are proposed, tested and reviewed |

<details>
<summary><b>Built with</b></summary>

<br>

StemDeck is built on **[Python 3.12](https://python.org)** managed via **[uv](https://github.com/astral-sh/uv)**, with a **[FastAPI](https://fastapi.tiangolo.com)** backend serving REST and Server-Sent Events. Stem separation uses **[Demucs](https://github.com/facebookresearch/demucs)** (`htdemucs_6s`), Meta AI's open-source 6-stem neural network. The optional on-demand lead/backing vocal split runs the UVR-MDX-NET Karaoke 2 model via **[audio-separator](https://github.com/nomadkaraoke/python-audio-separator)**, trained as part of the **[Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui)** project by Anjok07. Lyrics are transcribed with **[Whisper](https://github.com/openai/whisper)**. YouTube audio is fetched via **[yt-dlp](https://github.com/yt-dlp/yt-dlp)**; transcoding and mixing use **[FFmpeg](https://ffmpeg.org)**. BPM detection and key analysis run on **[librosa](https://librosa.org)**; loudness measurement uses **[pyloudnorm](https://github.com/csteinmetz1/pyloudnorm)** (ITU-R BS.1770). The frontend is vanilla JS with the Web Audio API, no framework and no build step; waveforms are rendered on `<canvas>` using min/max sample rendering. The repository also holds a **[Tauri v2](https://tauri.app)** desktop shell.

*Thanks to the creators and maintainers of all the open-source libraries that make StemDeck possible.*

</details>


<a name="disclaimer"></a>

## <img src="imgs/readme/flag.svg" width="26" align="top" alt=""> Disclaimer

StemDeck is a local audio stem separation tool intended for personal study, research, and experimentation. It is not a downloading service. Audio you import, and the stems made from it, are saved only in the library folder on the machine that runs StemDeck, and StemDeck does not upload, share or redistribute them. To find song details and lyrics it sends the song's name to the services named in its Settings and, only if you add an AcoustID key, an audio fingerprint; it does not send the audio itself.

YouTube and SoundCloud link support is provided via [yt-dlp](https://github.com/yt-dlp/yt-dlp) as a convenience. Automated downloading may violate YouTube's Terms of Service. You, the user, are solely responsible for ensuring you have the right to process any audio you submit, complying with the terms of service of any site you download from, and respecting the copyright of the material you work with.

You are also responsible for following the licenses of the underlying tools this project depends on (yt-dlp, Demucs, FFmpeg, PyTorch, and others listed in `pyproject.toml`).

The author(s) of StemDeck provide this software "as is", without warranty of any kind, and accept no responsibility or liability for how it is used.


## <img src="imgs/readme/shield.svg" width="26" align="top" alt=""> License

StemDeck is free software under the [GNU Affero General Public License v3.0 only](LICENSE) (AGPL-3.0-only). You may use, study, change and share it. If you change it and let other people use your version over a network, the AGPL asks you to offer them its source code too; the About dialog links to the source for that reason.

StemDeck releases up to and including 0.20.0 were published under Apache-2.0, and copies received under those terms keep them. This fork is AGPL-3.0-only.

StemDeck runs FFmpeg as a separate program, so FFmpeg's own license does not change StemDeck's.


## <img src="imgs/readme/globe.svg" width="26" align="top" alt=""> Contributing

Bug reports, feature suggestions and pull requests are welcome in the [issues](https://github.com/PinetheApple/stemdeck/issues) of this fork. See [Contributing](CONTRIBUTING.md) for how changes are tested and reviewed, and [SECURITY.md](SECURITY.md) to report a security problem.
