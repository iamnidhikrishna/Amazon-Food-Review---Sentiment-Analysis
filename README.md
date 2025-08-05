# Amazon Food Review Sentiment Analysis

## Project Description
This NLP project analyzes food product reviews from Amazon to predict sentiment using both traditional and transformer-based models. It compares the performance of VADER (a rule-based model) with RoBERTa (a pretrained transformer model) on the same dataset to demonstrate the gap between dictionary-based and deep contextual understanding in sentiment classification.

## Models Used
1. VADER Sentiment Analyzer (Bag of Words approach)
2. RoBERTa Transformer Model (cardiffnlp/twitter-roberta-base-sentiment)
3. HuggingFace Sentiment Pipeline (distilbert-base-uncased-finetuned-sst-2-english)

## Dataset
- Source: Amazon Fine Food Reviews
- Sample Size: 1000 reviews from `Reviews.csv`
- Features used: `Score`, `Summary`, `Text`, `HelpfulnessNumerator`, etc.

## Performance
- VADER and RoBERTa sentiment scores were compared against actual star ratings.
- RoBERTa showed more context-aware results in ambiguous or sarcastic reviews.
- Visual comparisons included bar plots and scatter comparisons of sentiment scores.

## Files
- `amazon-food-sentiment.ipynb` – Contains full implementation of data loading, preprocessing, model execution, and visualization
- `Reviews.csv` – Sample of the dataset used for testing

## How to Run
1. Clone the repository:
```

git clone [https://github.com/](https://github.com/)<your-username>/amazon-food-review-sentiment.git
cd amazon-food-review-sentiment

```

2. Install dependencies:
```

pip install -r requirements.txt

```

3. Run the notebook:
```

jupyter notebook amazon-food-sentiment.ipynb

```
Or use Google Colab if running locally is resource-heavy

## Requirements
See `requirements.txt` for the list of Python packages used in this project.



