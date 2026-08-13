# Adaptive Model Routing for Energy-Efficient LLM Responses


## Project overview

This project compares static LLM inference with adaptive model routing for English and Bengali questions.

- Static mode: all questions use google/flan-t5-base.
- Adaptive mode: simple questions use google/flan-t5-small; complex questions use google/flan-t5-base.
- Dataset: 100 parallel English-Bengali pairs, for 200 total questions.
- Metrics: input tokens, output tokens, inference latency, selected model, and estimated energy proxy.

Important: The energy metric is an estimated energy proxy. It is not direct physical GPU energy measured in Joules.

## Folder structure

data/       Dataset CSV file
docs/       Screenshots and documentation
figures/    Project-generated charts and figures
results/    Experimental CSV outputs
src/        Optional Python source files

## How to run

1. Open adaptive_routing_english_bengali.ipynb in Google Colab.
2. Select a GPU runtime if available.
3. Run notebook cells from top to bottom.

## Group members

- Tawhid Hossain Tomal — 2023-1-60-197
- Fatema Akter Nishi — 2023-1-60-256
- Hossain Sheikh — 2020-1-60-201
- Nahidul Islam — 2022-3-60-072