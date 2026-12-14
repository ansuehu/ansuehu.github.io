# ansuehu.github.io

Static demo pages for Latxa-Omni and Latxa-Omni-SNAC (Basque speech-to-speech) and Basque Whisper ASR, served by GitHub Pages at https://ansuehu.github.io/.

Each folder is one self-contained page (`index.html` plus its audio). `index.html` at the root lists them by hand: add a card there when you add a folder.

| Folder | Page | Built by |
| --- | --- | --- |
| `Latxa-Omni-SNAC-Results/` | Evaluation results, compared with other systems | By hand, from `docs/results/EVAL_RESULTS.md` in Latxa-Omni-SNAC |
| `Latxa-Omni-SNAC-Training-Data/` | Stage 1 and Stage 2 training data, with example rows | By hand, from `docs/guide/data.md` and the datasets on disk |
| `Latxa-Omni-SNAC-Qwen/` | Qwen3.5 thinker examples (early talker 57591, step 400) | `demo_page/build.py` in Latxa-Omni-SNAC |
| `Latxa-Omni-SNAC/` | First SNAC answers, Llama thinker 57250 (2026-11-02) | Gradio compare demo |
| `Latxa-Omni/` | Latxa-Omni paper examples | Uploaded |
| `Latxa-Omni-Datasets/` | Latxa-Omni speech datasets | Latxa-Omni |
| `Latxa-Omni-Speech-Comparison/` | OmniVoice vs Qwen TTS (281 MB of audio) | Latxa-Omni |
| `Whisper-Basque-Examples/` | Basque Whisper ASR examples | whisper-basque |

Audio of the Aholab studio recordings is kept off these public pages.
