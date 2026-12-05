# Tox21: Multitask Molecular Toxicity Prediction

## Project Overview

This project explores multitask molecular toxicity prediction using the Tox21 dataset.

The objective is to predict multiple toxicity-related biological responses from molecular structures represented as numerical fingerprints.

## Technologies Used
- VISUALISATION
- Python
- RDKit
- DeepChem
- PyTorch
- NumPy
- Scikit-learn
- Google Colab

## Methodology

1. Loaded the Tox21 dataset.
2. Validated molecular SMILES strings using RDKit.
3. Generated 1024-bit Morgan (ECFP) fingerprints.
4. Prepared labels and weights for 12 toxicity prediction tasks.
5. Evaluated models using random and scaffold-based data splits.
6. Implemented a multitask neural network using PyTorch.
7. Investigated class imbalance using positive class weights.

## Model Architecture

- Input: 1024 fingerprint features
- Hidden layer: 256 neurons
- Activation: ReLU
- Dropout: 0.2
- Output: 12 task-specific predictions

The model was trained using Adam and binary cross-entropy with logits.

## Experimental Results

| Experiment | Validation ROC-AUC | Test ROC-AUC |
|---|---:|---:|
| Random split (Day 5) | 0.7971 | 0.8108 |
| Scaffold split (original) | 0.7036 | 0.6803 |
| Scaffold split (class-weighted) | 0.7123 | 0.6920 |

*Note: These experiments use different split strategies and should not be interpreted as a perfectly controlled comparison.*

## Key Findings

- Random splits produced higher test performance than scaffold splits in these experiments.
- Scaffold-based evaluation provided a more challenging test of generalization to structurally different molecules.
- Class weighting improved the mean scaffold test ROC-AUC from 0.6803 to 0.6920 in this experiment.
- Class weighting did not improve every individual toxicity task.

## Limitations

- The experiments use a relatively simple neural network architecture.
- Performance may vary with random seeds and scaffold composition.
- Further hyperparameter tuning and external validation are needed.

## Future Work

- Experiment with graph neural networks.
- Explore additional molecular representations.
- Improve model evaluation and generalization.
- Investigate more advanced multitask learning approaches.

## Project Status

Completed initial Tox21 preprocessing, fingerprint generation, model training, and evaluation experiments.

More experiments and improvements are planned.
