# Hate speech detection

Fine-tunes several BERT-family models to classify short texts as hate speech or not, and compares them.

> The dataset contains offensive language.

## Data

- [Davidson et al.](https://github.com/t-davidson/hate-speech-and-offensive-language): labelled tweets
- [Measuring Hate Speech](https://huggingface.co/datasets/ucberkeley-dlab/measuring-hate-speech), UC Berkeley

Combined split: 31,652 training, 3,956 validation and 3,957 test examples.

## Results

| Model | Precision | Recall | F1 | Accuracy |
|---|---|---|---|---|
| BERTweet-large | 77% | 62% | 69% | 81% |
| DistilRoBERTa | 75% | 62% | 68% | 81% |
| BERT base | 74% | 62% | 68% | 77% |
| BERTweet base | 66% | 62% | 64% | 75% |
| DistilBERT | 60% | 66% | 62% | 77% |
| FastText (baseline) | 68% | 50% | 58% | 75% |

These are recorded from earlier training runs; the checkpoints are not in the repository. The best models still miss about 38% of hate speech, so recall is the main thing to improve.

## Run it

```bash
pip install -r requirements.txt
(cd src && python download_datasets.py)
python src/preprocess.py --input data/processed/davidson_processed.csv --output data/processed/davidson_cleaned.csv --text-column tweet
python src/preprocess.py --input data/processed/berkeley_processed.csv --output data/processed/berkeley_cleaned.csv
python src/train.py
python src/inference.py --model bert --text "your text here"
```

`train_roberta.py`, `train_distilbert.py` and `train_bertweet.py` train the other models. `python dashboard/terminal_dashboard.py` prints the results table.

`inference.py` also checks a short list of explicit phrases before using the model. The results above are for the models alone.

## License

MIT
