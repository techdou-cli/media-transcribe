# media-transcribe

<!-- techdou-show:begin -->

[English](README.en.md)

![media-transcribe 项目配图](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

在本机把访谈、会议、播客或讲座的音视频转为全文、字幕和带时间戳的逐句稿。支持批量处理和三十多种语言，转录时音视频不出机器。

## 运行环境

- 安装 Python、适合本机的 ONNX Runtime 和 `ffmpeg`。默认使用 DirectML（`DML`），也可以选择 CUDA、CPU 或 TensorRT（`TRT`）。
- 准备 [HaujetZhao/Qwen3-ASR-GGUF](https://github.com/HaujetZhao/Qwen3-ASR-GGUF) 引擎和模型。Qwen3-ASR-1.7B 负责转录，Qwen3-ForceAligner-0.6B 负责字级时间戳。Windows 用户需要与引擎版本配套的动态链接库。
- 复制 [.env.example](.env.example) 为 `.env`，填入 `QWEN3_ASR_ENGINE_DIR` 和 `QWEN3_ASR_MODEL_DIR`。也可以设置同名环境变量，或传入 `--engine-dir <路径> --model-dir <路径>`。命令行参数优先，其次是环境变量和 `.env`。

## 快速开始

在仓库根目录打开 PowerShell。先运行自检，所有项目通过后再开始转录。在纯 CPU 环境里，自检和正式转录都加 `--provider CPU`。

~~~powershell
python scripts\oral_pipeline.py --doctor
python scripts\oral_pipeline.py --doctor --provider CPU

python scripts\oral_pipeline.py a.mp4 b.mp3
python scripts\oral_pipeline.py --folder .\raw --out-dir .\transcripts

python scripts\oral_pipeline.py --search "关键词" --out-dir .\transcripts
~~~

目录模式会递归扫描。`--search` 会在逐句稿里定位短语并返回时间戳。若在 ChatCut 项目内添加或编辑字幕，请使用 `chatcut:transcription`。

## 输出四件套

启用时间戳对齐时，每个输入文件会生成以下四种产物。

| 产物 | 内容 |
| --- | --- |
| `<名>.txt` | 按标点换行的全文 |
| `<名>.srt` | 按句切分的字幕 |
| `<名>.json` | 字级时间戳，条目为 `{text, start, end}`，单位是秒 |
| `<名>_timed.md` | 逐句稿，时间行形如 `[MM:SS.mmm - MM:SS.mmm] 文本` |

默认在输入文件旁写出结果，可能覆盖同名产物。显式使用 `--out-dir` 时，脚本会拒绝覆盖已有文件。如果同批次里有多个输入会写到同一个输出文件名，先改名或分开转录。

## 常用参数

| 参数 | 默认 | 用法 |
| --- | --- | --- |
| `--lang` | `Chinese` | 指定转录语言 |
| `--provider` | `DML` | 选择编码器后端，支持 `DML`、`CUDA`、`CPU` 和 `TRT` |
| `--device` | `auto` | 选择 GGUF 解码设备 `cpu` 或 `gpu`，自动模式随 CPU 后端使用 CPU，其余后端使用 GPU |
| `--no-ts` | 关闭 | 只需文本时跳过时间戳对齐 |
| `--chunk-size` | `40` | 每段音频的秒数 |
| `--out-dir` | 输入文件所在目录 | 相对路径以命令启动目录为准 |
| `--search` | 按需 | 在已生成的逐句稿里搜索并返回时间戳 |
| `--doctor` | 按需 | 检查运行环境 |

Agent 使用说明、完整参数和排查方法见 [SKILL.md](SKILL.md)。转录入口为 [scripts/oral_pipeline.py](scripts/oral_pipeline.py)。

## 许可证

[MIT](LICENSE)。转录和对齐引擎来自上文链接的 Qwen3-ASR-GGUF 项目。
