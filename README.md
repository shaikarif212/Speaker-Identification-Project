# NeuroFusionNet: Multi-Head Speaker Identification

## Project Overview

NeuroFusionNet is a multimodal deep learning framework designed for speaker identification and dysarthric speech classification. The proposed architecture combines multiple acoustic feature representations with deep neural network components to learn speaker-specific and speech-related characteristics.

The system integrates MFCC, Log-Mel Spectrogram, and Short-Time Fourier Transform (STFT) features through parallel CNN branches, followed by feature fusion, Multi-Head Attention, residual learning, BiLSTM, and Transformer-based temporal modeling.

## Architecture

The proposed model consists of:

1. Input speech preprocessing
2. MFCC feature extraction (40 coefficients)
3. Log-Mel Spectrogram extraction (80 filterbanks)
4. STFT feature extraction (257 frequency bins)
5. Parallel CNN feature encoders
6. Feature-level fusion
7. Four-head Multi-Head Attention
8. Residual CNN blocks
9. Bidirectional LSTM
10. Transformer encoder
11. Temporal Attention Pooling
12. Multi-task classification heads

### Output Tasks

- Speaker Identification using an ArcFace-based classification head.
- Dysarthria Detection using a binary classification head.

## Datasets

The implementation includes support for:

- LibriSpeech
- TORGO
- Mozilla Common Voice

The datasets are stored separately in Google Drive and are not included in this repository.

Users must obtain the datasets separately and configure their dataset directory before running the notebook.

## Technologies

- Python
- PyTorch
- TorchAudio
- Librosa
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Training Configuration

- Audio sampling rate: 16 kHz
- Audio segment duration: 3 seconds
- Batch size: 16
- Training epochs: 10
- Optimizer: AdamW
- Learning-rate scheduler: Cosine Annealing
- Regularization: SpecAugment
- Speaker classification: ArcFace-based head

## Repository Contents

- `multihead speaker identification.ipynb` – Complete project implementation.

## How to Run

1. Open the notebook using Google Colab.
2. Connect Google Drive.
3. Obtain the required datasets.
4. Configure the dataset paths.
5. Install the required dependencies.
6. Execute the notebook cells sequentially.
7. Review the training and evaluation outputs.

## Project Category

B.Tech Final-Year Major Project

## Author

SK. Arif
