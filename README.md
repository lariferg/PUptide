# PUptide
PUptide is a biased SVM classifier that predicts whether consensus proprotein convertase motifs are cleaved.

Consensus proprotein convertase motif: (R/K)-X<sub>n</sub>-(R/K) where X is any amino acid and n = 0, 2, 4 or 6

## Associated paper
PUptide: Predicting proprotein convertase cleavage sites using learned protein representations and positive–unlabelled learning
(bioRxiv pending)

The source data used to generate PUptide are available on [Hugging Face](http://huggingface.co/datasets/lariferg/PUptide/tree/main).

[Datasets](https://github.com/lariferg/PUptide/tree/main/datasets) and [model weights](https://github.com/lariferg/PUptide/tree/main/PUptide) are available here in this GitHub repository.

## Running PUptide

The simplest way to use PUptide is to use the [one-click PUptide colab notebook](https://colab.research.google.com/github/lariferg/PUptide/blob/main/One-click%20PUptide.ipynb).

Note that you will need a [BioLib account](https://biolib.com/sign-up/) to run DeepTMHMM2 predictions (optional), and a [Biohub account and API key](https://biohub.ai/api-access/api-keys) to obtain ESMC embeddings. Both are available at no cost.

## How to train a PUptide
If you want to train your own PUptide:
  - Training dataset: https://github.com/lariferg/PUptide/blob/main/datasets/human_training.csv
  - ESMC embeddings: https://huggingface.co/datasets/lariferg/PUptide/blob/main/ESMC_embeddings/esmc_embeddings_layer78.h5
  - Script: [PUptide_training.ipynb](https://githubtocolab.com/lariferg/PUptide/blob/main/PUptide/PUptide_training.ipynb)

## PUptide x worms
If you want to try PUptide on an independent _C. elegans_ dataset:
  - Validation dataset: https://github.com/lariferg/PUptide/blob/main/datasets/celegans_test.csv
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
