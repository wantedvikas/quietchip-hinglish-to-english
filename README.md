<p align="center">
  <img src="assets/logo.svg" alt="Quietchip Hinglish to English" width="640">
</p>

<p align="center">
  <b>Translate Hinglish (Hindi typed in English letters) into clear English, right in your browser.</b><br>
  A 111 MB model downloads once, runs on your CPU, and never sends a word anywhere.
</p>

<p align="center">
  <a href="https://huggingface.co/spaces/vikasghodke/quietchip-hinglish-en-demo"><img alt="Live demo" src="https://img.shields.io/badge/live%20demo-Hugging%20Face%20Space-e8590c?logo=huggingface&logoColor=white"></a>
  <a href="https://quietchip.com/hinglish-to-english/"><img alt="Use it on Quietchip" src="https://img.shields.io/badge/use%20it%20on-quietchip.com-1c1a17"></a>
  <a href="https://huggingface.co/vikasghodke/quietchip-hinglish-en-onnx"><img alt="Model" src="https://img.shields.io/badge/model-quietchip--hinglish--en--onnx-ffd8a8?logo=huggingface"></a>
  <br>
  <img alt="chrF 55.2" src="https://img.shields.io/badge/chrF-55.2%20(copy%2035.3)-2b8a3e">
  <img alt="Size 111 MB" src="https://img.shields.io/badge/size-111%20MB%20int8-6b645a">
  <img alt="Runs in browser" src="https://img.shields.io/badge/runs%20in-browser%20(WASM)-6b645a?logo=webassembly&logoColor=white">
  <img alt="ONNX Runtime Web" src="https://img.shields.io/badge/ONNX%20Runtime-Web-005ced?logo=onnx&logoColor=white">
  <img alt="0 bytes sent" src="https://img.shields.io/badge/data%20sent-0%20bytes-2b8a3e">
  <a href="LICENSE"><img alt="MIT licence (code)" src="https://img.shields.io/badge/code-MIT-blue"></a>
  <img alt="CC-BY-4.0 (model)" src="https://img.shields.io/badge/model-CC--BY--4.0-blue">
</p>

---

## What it does

You type the way you text:

| Hinglish | English (this model) |
|---|---|
| mujhe 30 minutes me jagao | Wake me up in 30 minutes |
| meeting 3 baje shift kar do please | Shift meeting at 3 please |
| Report kal subah tak bhej dunga. | The report will be sent by tomorrow morning. |
| bhai aaj office nahi aa paunga, report kal bhej dunga | brother i cant get the office today, the report will be sent tomorrow |

It reads the Roman letters directly: no Devanagari step, no server, no account.

## Why

- **Private by design.** The page downloads the model from Hugging Face once; after that, translating is pure maths in your tab. Nothing you type is uploaded. It even works offline.
- **Small.** 111 MB (int8). The 1.5B-parameter LLM we used before was 877 MB and needed a desktop GPU. This one runs on the CPU, phones included.
- **Measured.** chrF **55.2** on 60 held-out real Hinglish chat lines (CMU Hinglish DoG test set), against **35.3** for simply copying the input. The model never saw those lines in training.

## Try it

- **Chat-style demo:** <https://huggingface.co/spaces/vikasghodke/quietchip-hinglish-en-demo> (this repo's `index.html`)
- **Full tool:** <https://quietchip.com/hinglish-to-english/> with .txt and PDF upload, line-by-line view, downloads, and hand-off to Grammar Fixer, Summarizer, Tone Changer and Text to Speech.

### Run it yourself

It is one static HTML file, so any web server works:

```bash
git clone https://github.com/wantedvikas/quietchip-hinglish-to-english
cd quietchip-hinglish-to-english
python3 -m http.server 8000
```

Then open <http://localhost:8000>. The first load fetches ~108 MB from Hugging Face; your browser caches it.

## How it works

```
Hinglish text
  └─ split into sentences
      └─ SentencePiece unigram tokenizer (Viterbi over source.spm scores, in plain JS)
          └─ MarianMT encoder (ONNX, int8)  ─┐
                                             ├─ greedy decoding, up to 128 tokens
          └─ MarianMT decoder (ONNX, int8)  ─┘
              └─ English
```

- **Base model:** [Helsinki-NLP/opus-mt-mul-en](https://huggingface.co/Helsinki-NLP/opus-mt-mul-en) (CC-BY-4.0).
- **Fine-tuning data:** [findnitai/english-to-hinglish](https://huggingface.co/datasets/findnitai/english-to-hinglish) (Apache-2.0), 189k pairs used in reverse. Every CMU test line was held out.
- **Training:** 2 epochs on a free Colab T4, then exported with Optimum and quantised to int8 (QUInt8 dynamic).
- **Runtime:** [onnxruntime-web](https://www.npmjs.com/package/onnxruntime-web) 1.21 on WebAssembly, single thread.
- **Tokenizer:** a real SentencePiece unigram tokenizer written in ~40 lines of JS. It matches Python `sentencepiece` on 533/533 test sentences. A simple longest-match tokenizer breaks this model ("pie pie pie"), so use this one if you embed the model elsewhere.

## Files

| File | What |
|---|---|
| `index.html` | The whole demo: UI, tokenizer, ONNX inference |
| `assets/logo.svg` | Logo |

Model files (`translator/` on [the model repo](https://huggingface.co/vikasghodke/quietchip-hinglish-en-onnx)): `encoder_model_quantized.onnx` (52 MB), `decoder_model_quantized.onnx` (59 MB), `source.spm`, `vocab.json`, `config.json`.

## Limits

It gets the gist of everyday Hinglish, but it is not perfect:

- Idioms and slang can come out literal ("mera leg day hai" → "my leg is a day").
- It writes lower case sometimes and may drop small words.
- Check anything important before you send it.

## Part of Quietchip

[Quietchip](https://quietchip.com) is 250+ free AI tools that run 100% in your browser: the AI runs quietly on your chip and sends nothing out.

## Credits and licence

- Demo code: [MIT](LICENSE).
- Model: CC-BY-4.0, *Quietchip Hinglish-to-English* by Vikas Ghodke, fine-tuned from Opus-MT mul-en by Helsinki-NLP (University of Helsinki).
- Training data: findnitai/english-to-hinglish, Apache-2.0. Evaluation: CMU Hinglish DoG.
