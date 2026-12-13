# Document OCR (LightOnOCR-3 or OCRia-nano, in the browser)

Drop a scan, photo or PDF (or press **Try an example** for a handwritten air waybill) and read it into Markdown, running entirely in your browser. Nothing is uploaded. Pick one of two readers in the top bar:

- **LightOnOCR-3** (0.8B vision-language model) on the GPU through WebGPU.
- **OCRia-nano** (32M-parameter detector, recognizers and layout model) on the CPU through WebAssembly.

Both offer **Text** and **Text + layout** (labelled blocks with boxes on the page). The choice of reader is remembered.

**Live:** https://ocr.warsztaty-ai.com/

## Requirements

- LightOnOCR-3: a recent Chrome or Edge with WebGPU enabled, and about 850 MB of download on first use.
- OCRia-nano: any current browser, and about 78 MB of download on first use (the LiteParse WebAssembly build plus the model files).

Both downloads are cached by the browser afterwards.

## Loading LightOnOCR-3

The page downloads the WebGPU build from [andrzej/LightOnOCR_webGPU](https://huggingface.co/andrzej/LightOnOCR_webGPU) on Hugging Face and keeps it in the browser's private storage (OPFS), so later visits load from disk.

## OCRia-nano

OCRia-nano-1.5 runs inside [LiteParse](https://github.com/run-llama/liteparse)'s WebAssembly build (`@llamaindex/liteparse-wasm` 2.23.4, Apache-2.0) in a Web Worker. LiteParse downloads the model files from the `v1.5.0` tag of [llamaindex/OCRia-nano](https://huggingface.co/llamaindex/OCRia-nano) and checks their sha256. Each page is rendered to an image first, so both readers see the same pixels; a PDF's own text layer is not used. Stop ends the worker, and a new one loads from the cache.

## Credits and licences

- [LightOnOCR-3-0.8B](https://huggingface.co/lightonai/LightOnOCR-3-0.8B) by LightOn (Apache-2.0).
- [OCRia-nano](https://huggingface.co/llamaindex/OCRia-nano) by LlamaIndex, used unchanged under the [OCRia-nano Model License](https://huggingface.co/llamaindex/OCRia-nano/blob/v1.5.0/LICENSE), based on Open RAIL-M. It is free for personal use, research and teaching, and for organizations under $2M in revenue and funding; its Attachment A use restrictions apply, including the one on services that compete with LlamaParse. The model files are fetched from Hugging Face by your browser and are not redistributed here.
- The browser build uses [transformers.js](https://github.com/huggingface/transformers.js), [LiteParse](https://github.com/run-llama/liteparse) and [pdf.js](https://mozilla.github.io/pdf.js/).
