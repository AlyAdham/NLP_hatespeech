# Hate Speech Detection System

This project implements a deep learning-based hate speech detection system using various transformer-based models. The system can classify text into different categories of hate speech, offensive language, or neutral content.

## Features

- Multiple pre-trained models (BERT, RoBERTa, DistilBERT, BERTweet)
- Data preprocessing and cleaning pipeline
- Model training and evaluation
- Interactive inference
- Performance visualization

## Installation

1. Clone the repository:
```bash
git clone https://github.com/AlyAdham/NLP_hatespeech.git
cd NLP_hatespeech
```

2. Create and activate a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

### Data Preparation
1. Place your dataset in the `data/` directory
2. Run the preprocessing script:
```bash
python src/preprocess.py
```

### Training
Train a model using the following command:
```bash
python src/train.py --model bert --epochs 5 --batch_size 32
```

### Evaluation
Evaluate a trained model:
```bash
python src/evaluate.py --model bert --model_path models/bert_best_model.pt
```

### Interactive Inference
Run the interactive inference script:
```bash
python src/inference.py --model bert --model_path models/bert_best_model.pt
```

## Project Structure
```
NLP_hatespeech/
├── data/                   # Datasets (raw and processed)
├── models/                 # Saved model checkpoints
├── notebooks/              # Jupyter notebooks for analysis
├── src/                    # Source code
│   ├── data_collection.py  # Data downloading utilities
│   ├── preprocess.py       # Data preprocessing
│   ├── models.py           # Model definitions
│   ├── train.py            # Training script
│   ├── evaluate.py         # Evaluation script
│   └── inference.py        # Inference utilities
├── .gitignore
├── requirements.txt
└── README.md
```

## Models

- BERT: Bidirectional Encoder Representations from Transformers
- RoBERTa: Robustly optimized BERT approach
- DistilBERT: Distilled version of BERT (smaller, faster)
- BERTweet: Pre-trained model for English Tweets

## License

This project is licensed under the MIT License - see the LICENSE file for details.
