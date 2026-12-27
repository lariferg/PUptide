# PUptide
PUptide is a biased SVM classifier that predicts whether consensus proprotein convertase motifs are cleaved.

Consensus proprotein convertase motif: (R/K)-X<sub>n</sub>-(R/K) where X is any amino acid and n = 0, 2, 4 or 6.

It was trained on a dataset of [reviewed human proteins from UniProt possessing the keyword KW-0165 (“Cleavage on pair of basic residues”)](https://www.uniprot.org/uniprotkb?facets=reviewed%3Atrue%2Cmodel_organism%3A9606&query=%28keyword%3AKW-0165%29&view=cards).

For independent evaluation, we used [reviewed C. elegans proteins from Uniprot possessing the keyword KW-0165 ("Cleavage of pair of basic residues")](https://www.uniprot.org/uniprotkb?facets=reviewed%3Atrue%2Cmodel_organism%3A6239&query=%28keyword%3AKW-0165%29&view=cards), as well as [unreviewed proteins containing agonist peptides uncovered in a system-wide screen](https://www.cell.com/cell-reports/fulltext/S2211-1247(23)01069-0).

This tool is can be used to make predictions on how proteins are proteolytically processed by proprotein convertases. It can also be used to discover candidate bioactive peptide precursors.

## Associated paper
PUptide: Predicting proprotein convertase cleavage sites using learned protein representations and positive–unlabelled learning
(research square pending)

The source data used to generate PUptide are available on [Hugging Face](http://huggingface.co/datasets/lariferg/PUptide/tree/main).

[Datasets](https://github.com/lariferg/PUptide/tree/main/datasets) and [model weights](https://github.com/lariferg/PUptide/tree/main/PUptide) are available here in this GitHub repository.

## Running PUptide

The simplest way to use PUptide is to use the [one-click PUptide colab notebook](https://colab.research.google.com/github/lariferg/PUptide/blob/main/One-click%20PUptide.ipynb). Note that PUptide uses cuML, so you must connect to a colab GPU runtime.

Other prerequisites include a [BioLib account](https://biolib.com/sign-up/) to run DeepTMHMM2 predictions (optional), and a [Biohub account and API key](https://biohub.ai/api-access/api-keys) to obtain ESMC embeddings. Both are available at no cost.

## How to train a PUptide
If you want to train your own PUptide:
  - Training dataset: [human_training.csv](https://github.com/lariferg/PUptide/blob/main/datasets/human_training.csv)
  - ESMC embeddings: [esmc_embeddings_layer78.h5](https://huggingface.co/datasets/lariferg/PUptide/blob/main/ESMC_embeddings/esmc_embeddings_layer78.h5)
  - Training script: [PUptide_training.ipynb](https://colab.research.google.com/github/lariferg/PUptide/blob/main/scripts/PUptide_training.ipynb)

## PUptide x worms
If you want to test PUptide on an independent _C. elegans_ dataset:
  - Independent test dataset: [celegans_test.csv](https://github.com/lariferg/PUptide/blob/main/datasets/celegans_test.csv)
  - ESMC embeddings: [esmc_embeddings_celegans_layer78.h5](https://huggingface.co/datasets/lariferg/PUptide/blob/main/ESMC_embeddings/celegans_validation/esmc_embeddings_celegans_layer78.h5)
  - Test script: [PUptide_test.ipynb](https://colab.research.google.com/github/lariferg/PUptide/blob/main/scripts/PUptide_test.ipynb)

## PUptide x human secretome
PUptide was used on the SignalP 6.0 and DeepTMHMM2 predicted human secretome:
  - Exploratory results: [final_predictions_expanded_human_secretome.csv](https://huggingface.co/datasets/lariferg/PUptide/blob/main/datasets/final_predictions_expanded_human_secretome.csv)
  - ESMC embeddings: [human_secretome](https://huggingface.co/datasets/lariferg/PUptide/tree/main/ESMC_embeddings/human_secretome)
  - Script to examine results: [PUptide_human_secretome_exploration.ipynb](https://colab.research.google.com/github/lariferg/PUptide/blob/main/scripts/PUptide_human_secretome_exploration.ipynb)

## Development of a PUptide
To develop PUptide, we initially started with AlphaFold 3 structural outputs and representations.
  - AF3 structures: [af3_output](https://huggingface.co/datasets/lariferg/PUptide/tree/main/AF3_outputs/af3_output)
  - Script using AF3-derived pLDDT and RSA for predictions: [PUptide_development_AF3_structural_features.ipynb](https://colab.research.google.com/github/lariferg/PUptide/blob/main/scripts/PUptide_development_AF3_structural_features.ipynb)<p style="line-height: 0.25;"></p> 
  - AF3 single representations: [single_embeddings.hdf5](https://huggingface.co/datasets/lariferg/PUptide/blob/main/AF3_embeddings/single_embeddings.hdf5)
  - Script using single representations for predictions: [PUptide_development_AF3_single_representations.ipynb](https://colab.research.google.com/github/lariferg/PUptide/blob/main/scripts/PUptide_development_AF3_single_representations.ipynb)<p style="line-height: 0.25;"></p>
  - AF3 pair representations: [AF3_embeddings](https://huggingface.co/datasets/lariferg/PUptide/tree/main/AF3_embeddings)
  - Script using pair representations for predictions: [PUptide_development_AF3_pair_representations.ipynb](https://colab.research.google.com/github/lariferg/PUptide/blob/main/scripts/PUptide_development_AF3_pair_representations.ipynb)<p style="line-height: 0.25;"></p>
  - Script using single and pair representations for predictions: [PUptide_development_AF3_single&pair_representations.ipynb](https://colab.research.google.com/github/lariferg/PUptide/blob/main/scripts/PUptide_development_AF3_single&pair_representations.ipynb)<p style="line-height: 0.25;"></p>

We then tested ESMC embeddings from the 6 billion parameter model, beginning with a layer sweep through the 80 transformer models. We found that an RBF SVM using layer 78 provided superior results to the AF3 model that uses both single and pair representations.
  - ESMC embeddings for the layer sweep: [layer_sweep](https://huggingface.co/datasets/lariferg/PUptide/tree/main/ESMC_embeddings/layer_sweep)
  - Script for the layer sweep: [PUptide_development_ESMC_layer_sweep.ipynb](https://colab.research.google.com/github/lariferg/PUptide/blob/main/scripts/PUptide_development_ESMC_layer_sweep.ipynb)<p style="line-height: 0.25;"></p>
  - Script for the comparison: 


## References

Language Modeling Materializes a World Model of Protein Biology.
Candido, S _et al._ _bioRxiv_ 2026.06.03.729735. https://doi.org/10.64898/2026.06.03.729735

SignalP 6.0 predicts all five types of signal peptides using protein language models.
Teufel, F. _et al._  _Nat Biotechnol_ 40, 1023–1025 (2022). https://doi.org/10.1038/s41587-021-01156-3

DeepTMHMM2 enables accurate prediction of transmembrane protein topology and subcellular location.
Teufel, F. _et al._ _bioRxiv_ 2026.08.24.746435. https://doi.org/10.64898/2026.08.24.746435

Accurate structure prediction of biomolecular interactions with AlphaFold 3.
Abramson, J. _et al._ _Nature_ 630, 493–500 (2024). https://doi.org/10.1038/s41586-024-07487-w
