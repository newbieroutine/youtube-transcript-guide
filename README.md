# How to get, export and summarize YouTube transcripts

Practical ways to turn a YouTube video into text: with YouTube's own transcript panel, with a command-line tool, or with a Chrome extension.

> Disclosure: I make one of the tools listed here, [YouTube™ Transcript & Subtitle Exporter](https://chromewebstore.google.com/detail/mjhdknbgcillemmhmmjkanheiajodfmj?utm_source=github&utm_medium=readme). The other methods work without it.

- [Which method should I use?](#which-method-should-i-use)
- [Export a YouTube transcript](#export-a-youtube-transcript)
- [Save a transcript to Obsidian as Markdown](#save-a-transcript-to-obsidian-as-markdown)
- [Download YouTube subtitles as SRT](#download-youtube-subtitles-as-srt)
- [Copy a transcript into NotebookLM or ChatGPT](#copy-a-transcript-into-notebooklm-or-chatgpt)
- [Get a transcript of a video that has no captions](#get-a-transcript-of-a-video-that-has-no-captions)
- [Summarize a YouTube video](#summarize-a-youtube-video)

## Which method should I use?

| You want | Easiest option |
|---|---|
| To read or copy one short video | YouTube's **Show transcript** panel |
| A TXT, SRT, VTT or Markdown file | A transcript extension |
| Many files from a script | [yt-dlp](https://github.com/yt-dlp/yt-dlp) |
| Text for a video with no captions | Speech-to-text (local or in an extension) |

## Export a YouTube transcript

**Without installing anything:** expand the video description, click **Show transcript**, then select the text in the panel and copy it. You will need to clean up the timestamps yourself.

**With the extension:** open the video, click the **Transcript** button next to Subscribe (or the extension icon), pick TXT, SRT, VTT or MD, and save the file. Exporting a single video is free.

## Save a transcript to Obsidian as Markdown

1. Open the video and click **Transcript** next to Subscribe.
2. Choose **MD** and save the file into your vault folder.

The note starts with the title, channel and link, keeps the video's chapters as headings, and with timestamps turned on, each one links back to that second of the video.

Step-by-step guide: [YouTube transcript to Obsidian](https://newbieroutine.github.io/guides/youtube-transcript-to-obsidian-markdown.html)

## Download YouTube subtitles as SRT

**Command line:**

```sh
yt-dlp --skip-download --write-subs --write-auto-subs --sub-langs en --convert-subs srt "VIDEO_URL"
```

(Converting to SRT needs ffmpeg.)

**In the browser:** in the extension, choose **SRT** and save. For your own videos, YouTube Studio can also download subtitle files.

Step-by-step guide: [Download YouTube subtitles as SRT](https://newbieroutine.github.io/guides/download-youtube-subtitles-srt.html)

## Copy a transcript into NotebookLM or ChatGPT

- NotebookLM can take the YouTube link directly as a source.
- If you want to check or trim the text first, use **Copy** in the extension and paste it. **Remove [Music]** and **Paragraphs** under Options make auto-captions easier to read.

Step-by-step guide: [YouTube transcript to NotebookLM or ChatGPT](https://newbieroutine.github.io/guides/youtube-transcript-to-notebooklm.html)

## Get a transcript of a video that has no captions

A video without captions has no transcript to copy, so the audio has to be converted to text.

- **Local and free:** run a speech-to-text model such as Whisper on audio you are allowed to use.
- **In the extension:** **Transcribe with AI (Pro)** listens while the video plays in your tab. You can try the first minute free. Shorts and live streams are not supported.

Step-by-step guide: [Transcripts for videos without captions](https://newbieroutine.github.io/guides/youtube-transcript-without-captions.html)

## Summarize a YouTube video

In the extension, click **Summarize with AI** to get a one-line summary, key points with clickable times and a summary of each section. You can copy it or download it as Markdown. The transcript text is sent to a server to write the summary ([privacy policy](https://newbieroutine.github.io/transcript-exporter-privacy/)). AI summaries can contain mistakes, so check anything important.

## Price

Exporting and copying are free, and so is one AI summary a day. Pro is $14.99 one-time and includes 200 AI summaries and 300 minutes of AI transcription every 30 days (up to 60 minutes of transcription a day). See [pricing](https://newbieroutine.github.io/pricing.html).

---

YouTube is a trademark of Google LLC. Other product names are trademarks of their respective owners. Not affiliated with Google, OpenAI or Obsidian.
