# Cutline

Turn a moment from a video into a vertical 720 × 1280 WebM clip in your browser. Cutline runs from a single HTML file and includes an animated demo.

[Open Cutline in your browser](https://swagas-ui.github.io/Cutline/)

## Run offline

Download [index.html](index.html) and open it in Edge or Chrome. No installation or build step is needed.

1. Preview the demo or drop a local MP4 or WebM onto the editor.
2. Choose a start time and a length of 1–60 seconds. The clip ends at the end of the source if it comes first.
3. Choose a zoomed crop or a blurred background. Add an optional opening title.
4. Select **Preview** to check the framing, then **Export clip**. Keep the tab visible until the download starts. A 15-second clip takes about 15 seconds to record.

## Privacy and compatibility

Cutline processes local files on your device. It has no upload service or analytics. Loading a direct video URL contacts the remote host. The host must allow cross-origin access. Use HTTPS links on the hosted site. Video platform watch pages are unsupported.

Input support depends on browser codecs. Export uses Canvas and MediaRecorder and produces WebM. The demo is silent. The progress bar is part of the exported video.

## Contributing

The interface, styles and JavaScript live in index.html. To test a change, preview the demo, export a short clip and open the resulting file in Cutline. Check both framing modes. For audio changes, also try a video with sound.

For bug reports, include your browser version, input format and steps to reproduce. Keep private recordings out of public issues.

## License

[MIT](LICENSE)
