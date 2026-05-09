Arabic Image Captioning Side Experiments :

This repository contains two side experiments developed for our study on Arabic image captioning on Flickr benchmarks.

The notebooks explore a simple Arabic image captioning pipeline based on:

- CLIP ViT-L/14 as the visual encoder
- AraT5v2 as the Arabic text decoder
- a two-phase fine-tuning setup

## Files

- experiment 1 (model 1).ipynb  
  Kaggle-based experiment with partial decoder unfreezing in Phase 1.

- experiment 2 (model 2).ipynb  
  Colab-based experiment with projection-only training in Phase 1, followed by partial decoder fine-tuning.

- requirements.txt  
  Python dependencies needed to run the notebooks.
