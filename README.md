# Surround Studio

Upmix stereo audio, or a video's soundtrack, to **5.1 or 7.1** right in your browser. Adjust each channel's level, edit parts of the track on a timeline, preview it live, and export the result. Nothing is uploaded: everything runs locally on your device.

**Live demo:** https://sobhen-sekhar-shoo.github.io/surround-studio/

## Features

- **Audio mode:** open any audio file your browser can decode, choose 5.1 or 7.1, set channel levels (default or manual), preview with per-channel waveforms and meters, and download.
- **Video mode:** separate and upmix a video's soundtrack, edit parts of it on a timeline with per-part channel levels, then attach the result back to the video.
- **Export formats:** WAV (16/24-bit, 32-bit float), AIFF, FLAC, raw PCM, AAC, MP3 (stereo or one file per channel), plus WAV + FFmpeg command for AC3, E-AC3, DTS and ALAC. MP4 export copies the original picture and adds AAC surround.

## Run locally

Single HTML file, no build step. Open `index.html` in a browser or serve the folder with any static server.

## Deploy to GitHub Pages

1. Put these files in the root of your repo.
2. Go to **Settings, Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

## Limits

- AAC and MP4 export need a browser with a built-in AAC encoder (current Chrome or Edge work best).
- The whole soundtrack is loaded into memory, so very long films may not fit.
- AC3, E-AC3 and DTS support up to 5.1 only.
- Stereo upmixing synthesizes a surround field; it cannot recover channels that were never recorded.

## Libraries (loaded from CDNs)

[lamejs](https://github.com/zhuker/lamejs), [mp4-muxer](https://github.com/Vanilagy/mp4-muxer), [mp4box.js](https://github.com/gpac/mp4box.js)

## License

MIT. See `LICENSE`.
