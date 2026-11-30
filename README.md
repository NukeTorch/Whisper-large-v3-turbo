# Whisper large-v3-turbo on NukeTorch

OpenAI's Whisper large-v3-turbo, speech to text on one Mac with NukeTorch 1.0.4, through an OpenAI-compatible route (`POST /v1/audio/transcriptions`), beside a text model.

**[Detailed benchmark report](https://nuketorch.ai/reports/whisper_large_v3_turbo_M5.pdf)**

## Benchmark summary

One MacBook Pro M5 Max with 48 GB, a text model loaded beside Whisper. Measured beside a text model that is not the one in the commands below; speed beside the 35B was not measured. Measured by the benchmark built into NukeTorch on the two standard LibriSpeech test sets, all 5,559 utterances, one request at a time. Best of two runs.

| LibriSpeech | Word error rate (M5 Max) | Speed on the M5 Max | Speed on the M4 Max |
|---|---:|---:|---:|
| test-clean, 2,620 utterances | 2.01% | 93.8 × real time | 35.6 × |
| test-other, 2,939 utterances | 3.92% | 84.9 × real time | 31.8 × |
| Both | 2.97% | 89.2 × real time | 33.6 × |

- The word error rate uses OpenAI Whisper's own English text normalizer, the usual way to score Whisper. The M4 Max gives 2.01%, 3.93% and 2.97% by the same scoring. With plain scoring (lower case, punctuation removed) the M5 Max gives 2.99%, 5.06% and 4.03%.
- Speed is seconds of audio per second of request time. The utterances are short (7 seconds on average), so each request's fixed cost counts.
- The speech model adds about 1.8 GB of memory.
- Text comes first: a transcription waits while a chat request is generating, so text speed does not change. On a server that is always generating text, a transcription can wait about 25 seconds (measured on an earlier build).
- In our runs the full speech suite took about 8 minutes on an M5 Max and 20 on an M4 Max.

NukeTorch Enterprise runs one model across machines by pipeline parallelism. It is by invitation. Ask for an evaluation license:

[![Request a NukeTorch Enterprise evaluation license](https://img.shields.io/badge/NukeTorch%20Enterprise-Request%20an%20evaluation%20license-121F47?style=for-the-badge)](mailto:contact@nuketorch.ai?subject=NukeTorch%20Enterprise%20evaluation%20request&body=Name%3A%0AOrganization%3A%0AMacs%20%28how%20many%2C%20which%20chips%2C%20memory%29%3A%0AModel%20or%20workload%3A%0A)

## Install

Use `curl`, not a browser, for the package and for the speech audio. This release is not yet notarized by Apple, and macOS blocks un-notarized programs downloaded with a browser.

```sh
curl -fsSL https://github.com/NukeTorch/nuketorch/releases/download/n1.0.4/install.sh | sh
```

The script downloads the package, checks its SHA-256, shows the license and asks you to accept it, then unpacks it into `~/NukeTorch`. Nothing is installed outside that folder. To remove NukeTorch, delete the folder.

Requirements: a Mac with an M5 Max or M4 Max chip and macOS 27.2 or later. macOS 26 is not supported. Other chips: coming. We tested on 48 GB.

## Get the models

The speech model is OpenAI's, unchanged, with the three small files the server reads beside it. It runs beside a text model, so download one too.

The first line gives you the `hf` command (or: `brew install hf`).

```sh
python3 -m venv ~/NukeTorch/hf-env && ~/NukeTorch/hf-env/bin/pip install -U huggingface_hub
~/NukeTorch/hf-env/bin/hf download NukeTorch/whisper-large-v3-turbo --local-dir ~/NukeTorch/models/whisper-large-v3-turbo
~/NukeTorch/hf-env/bin/hf download NukeTorch/Qwen3.6-35B-A3B-4bit-DFlash2 --local-dir ~/NukeTorch/models/Qwen3.6-35B-A3B-4bit-DFlash2
```

Model card: https://huggingface.co/NukeTorch/whisper-large-v3-turbo

## Run

```sh
cd ~/NukeTorch/nuketorch-n1.0.4-macos-arm64
./nuketorch-serve http \
  --model ~/NukeTorch/models/Qwen3.6-35B-A3B-4bit-DFlash2/Qwen3.6-35B-A3B-4bit \
  --draft-model ~/NukeTorch/models/Qwen3.6-35B-A3B-4bit-DFlash2/Qwen3.6-35B-A3B-DFlash2 \
  --hear-model ~/NukeTorch/models/whisper-large-v3-turbo \
  --port 8080
curl http://127.0.0.1:8080/v1/audio/transcriptions -F file=@recording.m4a -F model=whisper-large-v3-turbo
```

It transcribes English, without timestamps, and answers as `json` or `text`. It takes WAV, MP3, M4A, FLAC, AIFF and CAF.

## Repeat our numbers

The speech tests use LibriSpeech test-clean and test-other (V. Panayotov, G. Chen, D. Povey, S. Khudanpur; openslr.org/12), CC BY 4.0, converted from FLAC to WAV without loss. The audio is a separate download of about 1 GB, with its notice inside. Fetch it once with `curl`; it unpacks `nuketorch-librispeech.db` beside `nuketorch-serve`. Without it the speech test stops before it starts and says how to get it.

```sh
curl -fsSL https://github.com/NukeTorch/nuketorch/releases/download/n1.0.4/install-librispeech.sh | sh
cd ~/NukeTorch/nuketorch-n1.0.4-macos-arm64
./nuketorch-serve bench ~/NukeTorch/models/whisper-large-v3-turbo \
  --text-model ~/NukeTorch/models/Qwen3.6-35B-A3B-4bit-DFlash2
./nuketorch-serve report
```

`report` sets your run beside ours. Other commands: `bench --list` (what each test does), `bench --inputs` (every stored input with its license and source), `selftest` (the speech kernels are listed as not covered in this release).

Before you measure: turn off Spotlight indexing (`sudo mdutil -a -i off`; turn it back on with `sudo mdutil -a -i on`), turn off Siri, on a MacBook Pro plug in power and choose High Power, close other apps, and let the Mac cool down: rest it 5 minutes before a run and 5 minutes between tests run back to back.

## License

NukeTorch is free for personal use, schools and universities, and businesses and other organizations (not government entities or international organizations) that with their affiliates have less than US$10 million in revenue and fewer than 250 people, on up to 250 machines, each working alone. Everyone else may evaluate it for 30 days, then needs a commercial license: contact@nuketorch.ai. You may not offer its function itself to others: access to its API, or running, serving or fine-tuning models for them. Terms are in [LICENSE.md](https://github.com/NukeTorch/nuketorch/blob/n1.0.4/LICENSE.md). Whisper is MIT, by OpenAI.

**Powered by NukeTorch** · https://nuketorch.ai · Back to [NukeTorch/nuketorch](https://github.com/NukeTorch/nuketorch)
