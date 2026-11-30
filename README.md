# Surround Studio

Upmix stereo audio, or a video's soundtrack, to **5.1 or 7.1** right in your browser. Adjust each channel's level, edit parts of the track on a timeline, preview it live, and export the result. Nothing is uploaded: everything runs locally on your device.

**Live demo:** https://sobhen-sekhar-shoo.github.io/surround-studio/

## Features

### Audio mode
- Open any audio file your browser can decode (MP3, WAV, FLAC, OGG, M4A and more).
- Choose **5.1** or **7.1**.
- Use default channel levels, or set FL, FR, FC, LFE, SL, SR (plus BL and BR for 7.1) manually.
- Play the result and watch a waveform and live level meter for every channel.
- Download in the format you need (see below).

### Video mode
- Open a video. The soundtrack is separated and upmixed.
- A video player sits above a timeline showing video thumbnails and the audio waveform.
- Select parts of the timeline by dragging, or type exact times (for example `01:30:00` to `01:32:00`).
- Give each part its own channel levels. Sliders change the sound live while it plays.
- Click **Create video** to merge your edits into one audio track and attach it to the video.

## Download formats

| Group | Formats |
|---|---|
| All channels in one file | WAV 16-bit, 24-bit, 32-bit float; AIFF 16/24-bit; FLAC 16/24-bit; raw PCM; AAC |
| One file per channel (ZIP) | Mono WAV 24-bit, mono MP3 |
| Stereo downmix | MP3, WAV 16-bit, AAC |
| Finish with FFmpeg | AC3, E-AC3, DTS, ALAC (the page gives you a WAV and the exact `ffmpeg` command) |

MP3 can only hold two channels, which is why it is offered as a stereo downmix or as one file per channel.

Video export:
- **MP4**: the original picture is copied without re-encoding (H.264 or HEVC from an MP4, MOV or M4V file) and the new audio is added as AAC.
- **MKV, AVI, WebM, MOV and others**: the page saves the surround WAV and shows the `ffmpeg` command that attaches it to your video.

## How the upmix works

The stereo signal is split into parts and routed to the surround channels:

- **Front left and right** pass through unchanged.
- **Center** takes the shared (mid) signal.
- **LFE** is a low-pass (120 Hz) of the mix.
- **Surrounds** take the left-minus-right difference, delayed and filtered. In 7.1 the side and back channels use different delays.

This synthesizes a surround field from a stereo source. It cannot recover real surround information that was never recorded.

## Run locally

It is a single HTML file with no build step.

1. Download `index.html`.
2. Open it in a browser, or serve the folder with any static server.

## Deploy to GitHub Pages

1. Put `index.html` in the root of your repo.
2. Go to **Settings, Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

## Browser support and limits

- Works best in current **Chrome or Edge**. AAC and MP4 export depend on the browser's built-in AAC encoder (WebCodecs), and multichannel AAC is not available everywhere. If it fails, the page shows a message. WAV, AIFF, FLAC, MP3 and the ZIP options do not need it.
- Speakers and headphones fold surround audio down to stereo unless your device outputs multichannel audio.
- The whole soundtrack is loaded into memory, so it works best for music, clips and episodes. A full-length film may exceed what the browser allows.
- Built-in MP4 export needs an MP4, MOV or M4V source with H.264 or HEVC video.
- AC3, E-AC3 and DTS support up to 5.1 only.
- The live level changes on the timeline are approximate in timing (about 16 ms). The exported audio is exact, with 10 ms fades at the edges of each part.

## Libraries

Loaded from public CDNs:

- [lamejs](https://github.com/zhuker/lamejs): MP3 encoding
- [mp4-muxer](https://github.com/Vanilagy/mp4-muxer): writing MP4 files
- [mp4box.js](https://github.com/gpac/mp4box.js): reading MP4 files

An internet connection is needed the first time the page loads these.

## License

MIT. See `LICENSE`. The libraries above have their own licenses.
