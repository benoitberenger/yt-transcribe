# yt-transcribe

A small Bash script that turns a YouTube video into a transcript and a summary, locally:

1. downloads the audio only with [yt-dlp](https://github.com/yt-dlp/yt-dlp), as 16 kHz mono WAV;
2. transcribes it with `whisper-cli` from [whisper.cpp](https://github.com/ggml-org/whisper.cpp), to `.txt` and `.srt`;
3. has [Claude Code](https://claude.com/claude-code) summarise the transcript in Markdown (optional).

The script's messages and the summary prompt are in French.

## Requirements

- `yt-dlp` (and `ffmpeg`, which it uses for the conversion)
- `whisper-cli` built from whisper.cpp, and a ggml model; by default
  `~/dev/whisper.cpp/models/ggml-large-v3-turbo.bin`
- `claude` (Claude Code, signed in) for the summary; without it you still get the transcript

## Usage

```bash
./yt-transcribe.sh [-m MODEL] URL [LANGUAGE]
```

- `LANGUAGE`: whisper language code (`fr`, `en`, `es`...). Default: `auto`.
- `-m`, `--model`: Claude model for the summary (`opus`, `sonnet`, `haiku` or a full model name). Default: `opus`.
- `-h`, `--help`: show the help.

Examples:

```bash
./yt-transcribe.sh "https://www.youtube.com/watch?v=VIDEO_ID" en
SUMMARY=0 ./yt-transcribe.sh "https://youtu.be/VIDEO_ID"
```

## Environment variables

| Variable | Default | Effect |
| --- | --- | --- |
| `SUMMARY` | `1` | `0` skips the summary (transcript only). |
| `SUMMARY_LANG` | language of the transcript | Language of the summary (`fr`, `en`...). |
| `WHISPER_MODEL` | `~/dev/whisper.cpp/models/ggml-large-v3-turbo.bin` | Path to the whisper ggml model. |
| `OUT_DIR` | `~/Downloads/yt-transcripts` | Output folder. |

If yt-dlp is installed as a snap, `OUT_DIR` must stay in a non-hidden folder under `$HOME`: the snap cannot write to `/tmp` or to folders whose name starts with a dot.

## Output

For each video, in `OUT_DIR`, files named after the title and video id:

- `.wav`: the audio
- `.txt`: the transcript
- `.srt`: subtitles with timestamps
- `.resume.md`: the summary (also printed to the terminal)

The summary step runs Claude Code non-interactively with no tools, no MCP servers, no slash commands and no saved session, so the model can only write text. If the summary fails, the transcript is kept and the script exits with status 1.

## License

[The Unlicense](LICENSE): public domain, no attribution required.
