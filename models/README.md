# Model Checkpoints

This directory contains the trained model checkpoints for the hate speech detection system.

## Available Models

### BERT
- **File**: `bert/bert_best_model.pt`
- **Architecture**: BERT-base-uncased
- **Performance**: [Add your model's performance metrics here]

### RoBERTa
- **File**: `roberta/roberta_best_model.pt`
- **Architecture**: RoBERTa-base
- **Performance**: [Add your model's performance metrics here]

### DistilBERT
- **File**: `distilbert/distilbert_best_model.pt`
- **Architecture**: DistilBERT-base-uncased
- **Performance**: [Add your model's performance metrics here]

### BERTweet
- **File**: `bertweet/bertweet_best_model.pt`
- **Architecture**: BERTweet-base
- **Performance**: [Add your model's performance metrics here]

## Usage

To use a pre-trained model:

```python
from src.inference import load_model, predict

# Load the model and tokenizer
model, tokenizer = load_model('bert')  # or 'roberta', 'distilbert', 'bertweet'

# Make predictions
predictions = predict(model, tokenizer, ["Sample text to classify"])
print(predictions)
```

## Notes
- Model files are not tracked by git due to their large size
- To share models, consider using Git LFS or a cloud storage service
- Always verify the model's performance on your specific dataset before using it in production
