# Speech-To-Text-Generator-Agent

A simple and efficient Speech-to-Text (STT) agent utilizing OpenAI's **Whisper-large-v3** model. This project provides accurate automatic speech recognition (ASR) with support for word-level timestamps, multilingual transcription, and advanced decoding options for improved robustness.

Ideal for transcribing audio files with high fidelity, handling diverse accents, and extracting timed segments for downstream applications.

## Features

- State-of-the-art accuracy using Whisper-large-v3
- Word-level and segment-level timestamps (`return_timestamps=True`)
- Multilingual support (99+ languages)
- Customizable generation parameters (temperature sampling, beam search, compression ratio, no-speech threshold, etc.)
- Efficient inference with mixed precision (float16 on GPU)
- Single-file audio processing via Hugging Face pipeline

## Requirements

- Python 3.8+
- PyTorch with CUDA support recommended
- GPU with at least 10GB VRAM for optimal performance (CPU fallback available but slower)
