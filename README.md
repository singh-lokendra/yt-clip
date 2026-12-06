# yt-clip

Cut a clip out of a YouTube video, or a local video file, by start and end time.

```sh
brew install singh-lokendra/tap/yt-clip
```

This installs the dependencies too: `yt-dlp`, `ffmpeg` (with `ffprobe`) and `deno` (yt-dlp uses
it to solve YouTube's JS challenges).

## Usage

```sh
yt-clip <url|file> <start> <end> [name]
```

- `url|file`: a YouTube (or any yt-dlp supported) URL, or a path to a local video
- `start` / `end`: `HH:MM:SS`, `MM:SS` or seconds
- `name`: prefix for the output file (default `clip`)

The clip is written to the current directory as `<name>-<id>-<start>-<end>.mp4`, where `<id>` is
the video id (the file name, without extension, for a local file) and the colons in the times
become dots:

```sh
yt-clip "https://youtu.be/eJmpTKQHjP0" 00:34:00 00:38:30 spiritual-talk
# -> spiritual-talk-eJmpTKQHjP0-00.34.00-00.38.30.mp4
yt-clip "https://youtu.be/eJmpTKQHjP0" 34:00 38:30
# -> clip-eJmpTKQHjP0-34.00-38.30.mp4
yt-clip "https://youtu.be/eJmpTKQHjP0" 2040 2310 talk
# -> talk-eJmpTKQHjP0-2040-2310.mp4
yt-clip ~/Movies/talk.mkv 1:02:10 1:05:00 part2
# -> part2-talk-1.02.10-1.05.00.mp4
```

## How it works

Local files are cut directly with ffmpeg (H.264 + AAC, frame-accurate). For URLs:

1. Downloads the full video with yt-dlp's native downloader (8 parallel fragments) to
   `/tmp/yt-clip/<video-id>.mp4`. It never streams just the requested section, which is slow and
   fails for livestreams YouTube is still processing (`live_status=post_live`).
2. Cuts the clip from that file with ffmpeg (H.264 + AAC) and checks its duration with `ffprobe`.

The full video is kept in `/tmp/yt-clip`, so later clips from the same video download nothing.
macOS clears `/tmp` on reboot.

## Manual install

```sh
brew install yt-dlp ffmpeg deno
curl -fsSL https://raw.githubusercontent.com/singh-lokendra/yt-clip/master/bin/yt-clip -o /usr/local/bin/yt-clip
chmod +x /usr/local/bin/yt-clip
```

## License

GPL-3.0. See [LICENSE](LICENSE).
