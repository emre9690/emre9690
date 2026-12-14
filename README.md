# Emre

Student at TU Delft. I work on training language models with limited compute and on formal mathematics in Lean 4.

## Language models

**[turkish-llm-125m](https://github.com/emre9690/turkish-llm-125m)**: a 124.5M-parameter Turkish language model trained from scratch, covering tokenizer training, data pipeline, training and in-browser inference.

| | |
| --- | --- |
| Architecture | GPT-2-style decoder, 12 layers, 1,024-token context |
| Training data | 2.5B tokens from FineWeb-2 Turkish |
| Compute | One NVIDIA A10G, ~18.4 hours, ~$24 |
| Evaluation | 1.336 bits per byte on BOUN, vs. 1.539 for GPT-2 Turkish Cased |

[Browser demo](https://huggingface.co/spaces/eozer1/turkish-llm-125m-demo) · [Model on Hugging Face](https://huggingface.co/eozer1/turkish-llm-125m)

## Formal mathematics

- **[math](https://github.com/emre9690/math)**: proofs written in Lean 4
- **[verifier](https://github.com/emre9690/verifier)**: fork of a tool that reruns Lean proofs in isolation and checks them independently

## Hackathons

- **[StadKompas](https://github.com/emre9690/HackNL)** (HackNL 2025, 24 hours, with Aadit and Rohan): app that helps newcomers and international students in Rotterdam find recurring social activities such as study tables and board game nights
- **[hackMunich](https://github.com/emre9690/hackMunich)** (with Shady and Will): multi-agent pipeline that writes Verilog for legacy logic chips (e.g. the 74138) from their datasheets. AI coding agents produce the RTL, and every design is checked by simulation in Icarus Verilog against golden test vectors. Includes a FastAPI server and a live web UI for the pipeline.

## Other projects

- **[WebLab Downloader](https://github.com/emre9690/WebLab-TUD-DL)**: browser extension that exports TU Delft WebLab folders as Markdown
- **[Kilter Games](https://github.com/emre9690/kilter_board_game)**: browser games played on a Kilter climbing board over Bluetooth ([live](https://kiltergame.vercel.app))

## Contact

[Hugging Face](https://huggingface.co/eozer1) · or open an issue on any repository
