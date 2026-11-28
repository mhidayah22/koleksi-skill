---
name: video-clip-maker
description: "Turn a YouTube video into short clips: download with yt-dlp, transcribe with Whisper to SRT, find the funny or interesting moments, and cut 1080p clips with FFmpeg."
---

# Video Clip Maker

## Ask for the link and the choices

- Ask for the YouTube link when the user has not given one yet, since no step can run without it.

- Ask what kind of moments to find, such as funny, interesting, or surprising, and how many clips the user wants.

- Ask whether the clips should be full frame or split screen, and how long each clip should be when the user has a preference.

- Ask which language the video is in only when it is not obvious from the link or the title, since Whisper auto-detects the language when no language is given.

## Get the tools ready

- Check the tools before downloading anything with `which yt-dlp ffmpeg whisper`.

- ffmpeg 8.1.2 is installed and verified working on 24 Nov 2026, so use it for audio extraction, frame checks, and cutting.

- yt-dlp 2026.11.23 is installed in `~/workspace/video-clips/venv/bin/yt-dlp` (installed 24 Nov 2026; system pip refused it with PEP 668, so a venv was used). Use that path; verify with `~/workspace/video-clips/venv/bin/yt-dlp --version`. Its install page is github.com/yt-dlp/yt-dlp.

- Whisper was not installed on 24 Nov 2026, so install it on first use with `pip install openai-whisper` and verify with `whisper --version`. It downloads its model on first run, so allow time for that. Use faster-whisper when speed matters more than the last bit of accuracy.

- Work in a folder under `~/workspace/video-clips/<video-slug>/` and keep the downloaded video, the audio, the SRT, and the finished clips there. Do not use /tmp for media files, since it is a 512 MB tmpfs and a video will not fit.

## Download the video

- Download at most 1080p with `yt-dlp -f "bestvideo[height<=1080]+bestaudio/best[height<=1080]" --merge-output-format mp4 -o "%(title)s.%(ext)s" <url>`.

- Confirm the downloaded file plays and note its duration with `ffprobe -v error -show_entries format=duration -of csv=p=0 <file>`.

- Extract the audio for transcription with `ffmpeg -i <video.mp4> -vn -ac 1 -ar 16000 audio.wav`, since Whisper works best on 16 kHz mono audio.

## Known limits on this server (checked 24 Nov 2026)

- Downloading YouTube video files directly from this server does not work: the egress proxy changes IPv6 address on every request, while YouTube binds video URLs to the requesting IP, so every video download is rejected 403 — with or without login cookies, IPv4 or IPv6, yt-dlp or curl. The video page itself loads fine (title, playability OK); only the file download is blocked. Verified on two different videos.
- Exception found 24 Nov 2026 ~20:53 WIB: DEANKT GTA VI EP.5 (v-UPBdDH7yo, 3h15m) DOES download via `--extractor-args "youtube:player_client=android"` with no cookies — but only itag 18 (640x360, 360p); all higher formats have no URL (YouTube SABR-only experiment) and the tv/ios clients list no usable formats at all for it. EP.7 (4a3M-cp1wFc) still fails on every client including android. So per video, test the android client first: if itag 18 appears, sections can be cut at 360p; if extraction fails, the video is blocked.
- SaveFrom (savefrom.co.id) in the cloud browser does not work for a long video: its download button only opened ad tabs, and the direct download started but the browser's download capture expired before the 1.46 GB file finished (twice). Do not add SaveFrom-in-browser as a working route.
- The cloud browser CAN play YouTube videos (verified 24 Nov 2026), but it cannot capture large file downloads.
- When direct download fails here, the working route is downloading on the user's own PC (stable home IP) with `yt-dlp --download-sections` for just the needed moments, so only tens of MB are fetched instead of the whole video.

## Transcribe to SRT

- Run `whisper audio.wav --model small --output_format srt --output_dir .` and add `--language id` or another code only when the video language is known.

- Use model `base` for a quick pass on a long video and `small` for a better balance of speed and accuracy. Use `medium` only when the audio is noisy or the first pass is poor.

- Read the SRT that Whisper writes and keep its timestamps, since every cut later is built from them.

## Find the moments

- Read the full transcript and pick segments that match what the user asked for, such as jokes, surprising claims, or strong reactions, and note each segment start and end time from the SRT.

- Check each candidate moment against a few frames before cutting it, with `ffmpeg -ss <time> -i <video.mp4> -frames:v 1 frame.jpg`, and read the frame to confirm the moment looks right.

- Drop a candidate when the frames do not match the transcript moment, and pick the next best segment instead.

## Cut and render the clips

- Cut each clip frame accurately by re-encoding with `ffmpeg -ss <start> -to <end> -i <video.mp4> -c:v libx264 -crf 18 -preset fast -c:a aac <clip.mp4>`.

- Use `-c copy` instead of re-encoding only when a fast cut is enough and keyframe boundaries are acceptable, since copy cuts land on keyframes rather than exact times.

- Keep every clip at 1080p. When the source is smaller, do not upscale it and say so in the delivery.

- Build a split screen clip with the `hstack` filter for side by side or the `vstack` filter for top and bottom inside `-filter_complex`, scaling each input to the same size first.

- Name each clip with its moment and timestamp, such as `clip-01-funny-00-12-34.mp4`, so the user can tell them apart without opening each one.

## Deliver

- Hand over every finished clip as a file attachment with its timestamp and a one line description of the moment in it.

- Keep the SRT and the source video in the work folder, and mention where they are in case the user wants more clips later.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) for installing yt-dlp and checking its download options. Carry the video URL into the download command and verify the downloaded file plays.

## Alternatives for better results

- Offer a shorter highlight reel of the best moments when the user wants one video instead of separate clips.

- Offer subtitles burned into a clip with the SRT when the user wants the words on screen, using the `subtitles` filter in ffmpeg.
