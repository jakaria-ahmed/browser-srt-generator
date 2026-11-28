# AI Model Sources & Licensing

All Whisper speech recognition models are downloaded lazily at runtime directly by the user's browser from official Hugging Face ONNX repositories (`onnx-community`), derived from OpenAI's open-source multilingual Whisper checkpoints.

| Model | Repository | Approx. Download (q8) | Est. Browser RAM | Languages | License |
| --- | --- | --- | --- | --- | --- |
| Whisper Small (Recommended) | `onnx-community/whisper-small` | ~310 MB | ~1,500 MB | Multilingual (incl. Bengali & English) | MIT |
| Whisper Base | `onnx-community/whisper-base` | ~135 MB | ~750 MB | Multilingual (incl. Bengali & English) | MIT |
| Whisper Tiny | `onnx-community/whisper-tiny` | ~75 MB | ~450 MB | Multilingual (incl. Bengali & English) | MIT |

## Source Links
- Whisper Small ONNX: https://huggingface.co/onnx-community/whisper-small
- Whisper Base ONNX: https://huggingface.co/onnx-community/whisper-base
- Whisper Tiny ONNX: https://huggingface.co/onnx-community/whisper-tiny
- Upstream OpenAI Whisper: https://github.com/openai/whisper
- Inference Runtime (`@huggingface/transformers` + ONNX Runtime Web): https://github.com/huggingface/transformers.js

## Model Integrity & Caching
- Downloaded model weights are stored as binary ONNX tensors and JSON tokenizer configs inside the browser's Cache API (`transformers-cache`)—they are **never** executed as JavaScript.
- Hugging Face serves model files over HTTPS with Git LFS SHA-256 content addressing.
- Medium and Large-v3 models are intentionally **not** listed because they routinely exceed standard browser tab WebAssembly memory limits (2–4 GB) and cause tab crashes.
