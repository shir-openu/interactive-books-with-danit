# Third-party notices

## Included in this repository

**`danit/worker-tts_v46.mjs`** is a modified copy of `modules/worker-tts.mjs` of **HeadTTS 1.3.0**
(https://github.com/met4citizen/HeadTTS), MIT License. The changes:
- its two imports point at the package's own files on the CDN;
- read-only copies of the voice model's timings, and of the sound's loudness, travel with each audio message;
- Danit's own name is added to the pronouncing dictionary (da-NIT).
Nothing else the voice computes, says or encodes is changed. The license of HeadTTS:

```
MIT License

Copyright (c) 2025 Mika Suominen

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

**`danit/lib/danit_fast_voice_v004.bin`** holds parts of the voice model **Kokoro-82M** by hexgrad
(https://huggingface.co/hexgrad/Kokoro-82M), in the ONNX form with times by onnx-community
(https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX-timestamped), Apache License 2.0
([LICENSE-APACHE-2.0.txt](LICENSE-APACHE-2.0.txt)). Changed: the weights are packed into a smaller file, from which the
browser works them out again.

## Loaded at run time by Danit's page (not included here; each under its own license)

- three.js 0.180.0 (cdn.jsdelivr.net)
- @met4citizen/headtts 1.3 - the voice engine. It loads the Kokoro voice model and the voice "af_bella" from Hugging Face. It
  also loads @huggingface/transformers 4.0.0, and through it onnxruntime-web 1.25.0-dev.20260327-722743c0e2, both from
  cdn.jsdelivr.net.
- @huggingface/transformers 4.3.2 with the speech recogniser onnx-community/moonshine-base-ONNX (Hugging Face)
- @ricky0123/vad-web 0.0.31 (Silero voice activity detection)
- onnxruntime-web 1.22.0

## On the server

Danit's answers come from the server of her avatar app (danit-brain on Vercel). It uses @anthropic-ai/sdk, installed by the host from npm.
