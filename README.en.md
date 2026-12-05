# media-transcribe

<!-- techdou-show:begin -->

[简体中文](README.md)

![media-transcribe project illustration](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

Transcribe interviews, meetings, podcasts, or lectures on your own machine and get full transcripts, subtitles, and timestamped transcripts by sentence. The workflow handles batches in more than 30 languages and keeps your recordings local during transcription.

## Requirements

- Install Python, ONNX Runtime for your system, and `ffmpeg`. The default provider is DirectML (`DML`). CUDA, CPU, and TensorRT (`TRT`) are available as alternatives.
- Prepare the [HaujetZhao/Qwen3-ASR-GGUF](https://github.com/HaujetZhao/Qwen3-ASR-GGUF) engine and models. Qwen3-ASR-1.7B transcribes the audio, and Qwen3-ForceAligner-0.6B aligns the timestamps. On Windows, use the dynamic libraries that match your engine release.
- Copy [.env.example](.env.example) to `.env` and set `QWEN3_ASR_ENGINE_DIR` and `QWEN3_ASR_MODEL_DIR`. You can also set these as environment variables or pass `--engine-dir <path> --model-dir <path>`. Command-line arguments take precedence, followed by environment variables and then `.env`.

## Quick start

Open PowerShell in the repository root. Run the environment check and proceed once all checks pass. On a CPU-only system, add `--provider CPU` to both the check and the transcription command.

~~~powershell
python scripts\oral_pipeline.py --doctor
python scripts\oral_pipeline.py --doctor --provider CPU

python scripts\oral_pipeline.py a.mp4 b.mp3
python scripts\oral_pipeline.py --folder .\raw --out-dir .\transcripts

python scripts\oral_pipeline.py --search "keyword" --out-dir .\transcripts
~~~

Folder mode searches recursively. `--search` looks up a phrase in the sentence-by-sentence transcripts and returns timestamps. To add or edit captions inside a ChatCut project, use `chatcut:transcription`.

## Output files

With timestamp alignment enabled, each input file produces four outputs.

| Output | Contents |
| --- | --- |
| `<name>.txt` | Full transcript with line breaks based on punctuation |
| `<name>.srt` | Subtitles split by sentence |
| `<name>.json` | Fine-grained timestamp entries in seconds, each with `{text, start, end}` |
| `<name>_timed.md` | Transcript with timestamped lines such as `[MM:SS.mmm - MM:SS.mmm] text` |

By default, outputs go next to the input and may overwrite matching files. With an explicit `--out-dir`, the script refuses to overwrite existing outputs. If two inputs in the same batch would produce the same output name, rename them or run them separately.

## Common options

| Option | Default | Purpose |
| --- | --- | --- |
| `--lang` | `Chinese` | Set the transcription language |
| `--provider` | `DML` | Select the encoder provider from `DML`, `CUDA`, `CPU`, and `TRT` |
| `--device` | `auto` | Select the GGUF decoding device, `cpu` or `gpu`. Auto selects the CPU with the CPU provider and the GPU otherwise |
| `--no-ts` | Off | Skip timestamp alignment when you only need text |
| `--chunk-size` | `40` | Chunk length in seconds |
| `--out-dir` | Input directory | Relative paths are resolved from the working directory |
| `--search` | On request | Find phrases and timestamps in existing transcripts |
| `--doctor` | On request | Check the runtime environment |

See [SKILL.md](SKILL.md) for agent instructions, more options, and troubleshooting. The transcription entry point is [scripts/oral_pipeline.py](scripts/oral_pipeline.py).

## License

[MIT](LICENSE). This workflow uses the Qwen3-ASR-GGUF transcription and alignment engine linked above.
