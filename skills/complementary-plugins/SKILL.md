---
name: complementary-plugins
description: List and install plugins that complement text-corpus-analysis: transcription-pipeline. Use on "related plugins".
---

# Complementary plugins

Plugins that split a job with `text-corpus-analysis` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `transcription-pipeline` | `danielrosehill` | Transcription in stages: collect (local, Drive, S3, URL), preprocess (EQ, denoise, silence trim), transcribe (OpenRouter/Gemini Flash, AssemblyAI,… | https://github.com/danielrosehill/Transcription-Pipeline |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install transcription-pipeline@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- transcription-pipeline produces clean text, text-corpus-analysis runs topic modelling on the corpus.
