# PUptide
PUptide is a biased SVM classifier that predicts whether consensus proprotein convertase motifs are cleaved.

Consensus proprotein convertase motif: (R/K)-X<sub>n</sub>-(R/K) where X is any amino acid and n = 0, 2, 4 or 6

## Associated paper
PUptide: Predicting proprotein convertase cleavage sites using learned protein representations and positive–unlabelled learning
(bioRxiv pending)

The source data used to generate PUptide are available on [Hugging Face](http://huggingface.co/datasets/lariferg/PUptide/tree/main).

[Datasets](https://github.com/lariferg/PUptide/tree/main/datasets) and [model weights](https://github.com/lariferg/PUptide/tree/main/PUptide) are available here in this GitHub repository.

## Running PUptide

The simplest way to use PUptide is to use the [one-click PUptide colab notebook](https://colab.research.google.com/github/lariferg/PUptide/blob/main/One-click%20PUptide.ipynb). Note that PUptide uses cuML, so you must connect to a colab GPU runtime.

Note that you will need a [BioLib account](https://biolib.com/sign-up/) to run DeepTMHMM2 predictions (optional), and a [Biohub account and API key](https://biohub.ai/api-access/api-keys) to obtain ESMC embeddings. Both are available at no cost.

## How to train a PUptide
If you want to train your own PUptide:
  - Training dataset: https://github.com/lariferg/PUptide/blob/main/datasets/human_training.csv
  - ESMC embeddings: https://huggingface.co/datasets/lariferg/PUptide/blob/main/ESMC_embeddings/esmc_embeddings_layer78.h5
  - Training Script: https://colab.research.google.com/github/lariferg/PUptide/blob/main/scripts/PUptide_training.ipynb

## PUptide x worms
If you want to test PUptide on an independent _C. elegans_ dataset:
  - Validation dataset: https://github.com/lariferg/PUptide/blob/main/datasets/celegans_test.csv
  - ESMC embeddings: placeholder
  - Script: [PUptide_validation.ipynb](https://githubtocolab.com/lariferg/PUptide/blob/main/PUptide/PUptide_validation.ipynb)

## PUptide x human secretome
If you want to try out PUptide on the SignalP 6.0 and DeepTMHMM2 predicted human secretome:
  - Exploratory dataset: placeholder
  - ESMC embeddings: placeholder
  - Script: [PUptide_validation.ipynb](https://githubtocolab.com/lariferg/PUptide/blob/main/PUptide/PUptide_validation.ipynb)

## Development of a PUptide
To develop PUptide, we initially started with AlphaFold 3 structural outputs and representations.
  - AF3 structures:
    - Predicted structures: placeholder
    - Script: [PUptide_development_AF3structure.ipynb](https://githubtocolab.com/lariferg/PUptide/blob/main/PUptide/PUptide_validation.ipynb)
  - AF3 reprentations:
    - Single representations:
    - Pair representations:
    - Combined model
    - Script: [PUptide_development_AF3representations.ipynb](https://githubtocolab.com/lariferg/PUptide/blob/main/PUptide/PUptide_validation.ipynb)

We then tested ESMC embeddings from the 6 billion parameter model and found that they provided better results.
    - ESMC-6B layer sweep:
      - Embeddings: 
      - Script: [PUptide_development_AF3structure.ipynb](https://githubtocolab.com/lariferg/PUptide/blob/main/PUptide/PUptide_validation.ipynb)
    - Comparison to AF3 representations:
      - Script: [PUptide_development_AF3structure.ipynb](https://githubtocolab.com/lariferg/PUptide/blob/main/PUptide/PUptide_validation.ipynb)

## References

Language Modeling Materializes a World Model of Protein Biology.
Candido, S _et al._ _bioRxiv_ 2026.06.03.729735; doi: https://doi.org/10.64898/2026.06.03.729735

SignalP 6.0 predicts all five types of signal peptides using protein language models.
Teufel, F. _et al._  _Nat Biotechnol_ 40, 1023–1025 (2022). https://doi.org/10.1038/s41587-021-01156-3

DeepTMHMM2 enables accurate prediction of transmembrane protein topology and subcellular location.
Teufel, F. _et al._ _bioRxiv_ 2026.08.24.746435; doi: https://doi.org/10.64898/2026.08.24.746435

Accurate structure prediction of biomolecular interactions with AlphaFold 3.
Abramson, J. _et al._ _Nature_ 630, 493–500 (2024). https://doi.org/10.1038/s41586-024-07487-w
