# MiniGPT Learning Lab

A reconstructed learning project based on the MiniGPT architecture, training settings, generation walkthroughs, and KV-cache lessons developed during the learning sessions.

> **Reconstruction note:** the original Colab notebook was not located in the accessible files. These notebooks are a faithful, runnable reconstruction from the architecture and parameters recorded during the learning sessions, not a byte-for-byte export of the original notebook.

## What's included

- `minigpt_part1_step_by_step.ipynb` — multi-cell notebook for learning and running each stage independently.
- `minigpt_part2_full_view_one_cell.ipynb` — the complete MiniGPT implementation in exactly one executable code cell.
- `docs/index.html` — three-tab GitHub Pages learning page: complete architecture diagram, full-view source with hover explanations, and consolidated Q&A.
- `docs/architecture.svg` and `docs/architecture.png` — complete architecture diagram.
- `docs/full_view.txt` — plain-text source used by the web page.

## Run in Google Colab

1. Upload either notebook to Google Colab.
2. Select a GPU runtime if available.
3. Run cells from top to bottom. The notebook downloads Tiny Shakespeare when `input.txt` is absent.
4. For Drive persistence, mount Drive and save `model.state_dict()` to your preferred path.

Configuration: batch 64, block 256, embedding 128, 4 heads, 4 blocks, dropout 0.1, AdamW learning rate 3e-4.

## Enable GitHub Pages

After the files are pushed:

1. Open **Settings → Pages** in the repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/docs`, then save.
4. GitHub will publish the page after deployment completes.

## Important implementation notes

- The model is a character-level text completer, not an instruction-following chatbot.
- `state_dict` stores weights only. Recreate the same architecture and character-to-ID mapping before loading.
- KV caching requires changes inside the attention layers and model forward path, not merely a change to the generation loop.
- The reported trainable parameter count is 842,817.
