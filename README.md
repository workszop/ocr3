# Document OCR (LightOnOCR-3, OCRia-nano or PaddleOCR-VL, in the browser)

Drop a scan, photo or PDF (or press **Try an example** for a handwritten air waybill) and read it into Markdown, running entirely in your browser. Nothing is uploaded. Pick one of three readers in the top bar:

- **LightOnOCR-3** (0.8B vision-language model) on the GPU through WebGPU.
- **OCRia-nano** (32M-parameter detector, recognizers and layout model) on the CPU through WebAssembly.
- **PaddleOCR-VL 1.8** (a layout detector plus a 0.9B vision-language model that reads the page block by block) on the GPU through WebGPU.

All three offer **Text** and **Text + layout** (labelled blocks with boxes on the page). The choice of reader is remembered.

**Live:** https://ocr.warsztaty-ai.com/

## Requirements

- LightOnOCR-3: a recent Chrome or Edge with WebGPU enabled, and about 850 MB of download on first use.
- OCRia-nano: any current browser, and about 78 MB of download on first use (the LiteParse WebAssembly build plus the model files).
- PaddleOCR-VL: a recent Chrome or Edge with WebGPU and 16-bit shader support (`shader-f16`), and about 1.96 GB of download on first use.

The downloads are cached by the browser afterwards.

## Loading LightOnOCR-3

The page downloads the WebGPU build from [andrzej/LightOnOCR_webGPU](https://huggingface.co/andrzej/LightOnOCR_webGPU) on Hugging Face and keeps it in the browser's private storage (OPFS), so later visits load from disk.

## OCRia-nano

OCRia-nano-1.5 runs inside [LiteParse](https://github.com/run-llama/liteparse)'s WebAssembly build (`@llamaindex/liteparse-wasm` 2.23.4, Apache-2.0) in a Web Worker. LiteParse downloads the model files from the `v1.5.0` tag of [llamaindex/OCRia-nano](https://huggingface.co/llamaindex/OCRia-nano) and checks their sha256. Each page is rendered to an image first, so every reader sees the same pixels; a PDF's own text layer is not used. Stop ends the worker, and a new one loads from the cache.

## PaddleOCR-VL

transformers.js has no class for PaddleOCR-VL, so the page runs the model's ONNX graphs itself with [onnxruntime-web](https://www.npmjs.com/package/onnxruntime-web) 1.31.1 on WebGPU, and uses transformers.js only for the tokenizer. A page is read in two stages, as in PaddlePaddle's own pipeline:

1. **PP-DocLayoutV4** finds the blocks on the page (text, titles, tables, formulas, pictures and so on) and their reading order. The page code ports the pipeline's filtering and reading-order decoding.
2. **PaddleOCR-VL-1.8** reads each block's crop with the prompt for its kind: `OCR:` for text, `Table Recognition:` for a table (cell tokens, converted to an HTML table) and `Formula Recognition:` for a formula (LaTeX). Pictures, charts and seals are boxed but not read.

**Text** leaves out page furniture (headers, footers, page numbers, footnotes, margin text), as the pipeline's Markdown does; **Text + layout** shows every block with its PP-DocLayoutV4 label. **Faster** halves the image tokens spent on a large block.

The files come from two community ONNX conversions on Hugging Face, each pinned to a commit: [cursedhelm/PaddleOCR-VL-1.8-ONNX](https://huggingface.co/cursedhelm/PaddleOCR-VL-1.8-ONNX) (the fp16 build) and [sinkect/PP-DocLayoutV4-ONNX-WebGPU](https://huggingface.co/sinkect/PP-DocLayoutV4-ONNX-WebGPU). They are kept in the browser's private storage (OPFS), so later visits load from disk.

Known limits:

- The model sometimes falls into repeating one token, most often on a dense form that the layout stage labels as a single table. The page stops such a loop early and reads that block as plain text instead, so the form's text is kept but its table structure is not.
- Large blocks are slow on an integrated GPU: the vision encoder's cost grows faster than the block's size. A dense page takes a few minutes on an Intel Meteor Lake iGPU.
- Chart and seal recognition, and the pipeline's merging of a paragraph split across columns or pages, are not ported.

## Credits and licences

- [LightOnOCR-3-0.8B](https://huggingface.co/lightonai/LightOnOCR-3-0.8B) by LightOn (Apache-2.0).
- [OCRia-nano](https://huggingface.co/llamaindex/OCRia-nano) by LlamaIndex, used unchanged under the [OCRia-nano Model License](https://huggingface.co/llamaindex/OCRia-nano/blob/v1.5.0/LICENSE), based on Open RAIL-M. It is free for personal use, research and teaching, and for organizations under $2M in revenue and funding; its Attachment A use restrictions apply, including the one on services that compete with LlamaParse. The model files are fetched from Hugging Face by your browser and are not redistributed here.
- [PaddleOCR-VL-1.8](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8) and [PP-DocLayoutV4](https://huggingface.co/PaddlePaddle/PP-DocLayoutV4) by PaddlePaddle (Apache-2.0), run from the ONNX conversions by [cursedhelm](https://huggingface.co/cursedhelm/PaddleOCR-VL-1.8-ONNX) and [sinkect](https://huggingface.co/sinkect/PP-DocLayoutV4-ONNX-WebGPU) (both Apache-2.0). The layout filtering and reading order follow [PaddleX](https://github.com/PaddlePaddle/PaddleX) (Apache-2.0); the decoding loop follows the conversion's model card and [LocalScribe](https://github.com/FelipeEstevanatto/LocalScribe) (MIT). The model files are fetched from Hugging Face by your browser and are not redistributed here.
- The browser build uses [transformers.js](https://github.com/huggingface/transformers.js), [onnxruntime-web](https://github.com/microsoft/onnxruntime) (MIT), [LiteParse](https://github.com/run-llama/liteparse) and [pdf.js](https://mozilla.github.io/pdf.js/).
