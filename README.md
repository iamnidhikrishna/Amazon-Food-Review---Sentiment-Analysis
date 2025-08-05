# Amazon Food Review Sentiment Analysis

## Project Description
This NLP project analyzes food product reviews from Amazon to predict sentiment using both traditional and transformer-based models. It compares the performance of VADER (a rule-based model) with RoBERTa (a pretrained transformer model) on the same dataset to demonstrate the gap between dictionary-based and deep contextual understanding in sentiment classification.

## Models Used
1. VADER Sentiment Analyzer (Bag of Words approach)
2. RoBERTa Transformer Model (cardiffnlp/twitter-roberta-base-sentiment)
3. HuggingFace Sentiment Pipeline (distilbert-base-uncased-finetuned-sst-2-english)

## Dataset
- Source: [Amazon Fine Food Reviews](https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews)
- Sample Size: First 1000 reviews from `Reviews.csv` were used
- Features used: `Score`, `Summary`, `Text`, `HelpfulnessNumerator`, etc.
- Note: The full dataset is large and cannot be included in the repository. Please download it manually from Kaggle and place `Reviews.csv` in the project root or `data/` directory.

## Performance
- VADER and RoBERTa sentiment scores were compared against actual star ratings.
- RoBERTa showed more context-aware results in ambiguous or sarcastic reviews.
- Visual comparisons included bar plots and scatter comparisons of sentiment scores.

## Files
- `amazon-food-sentiment.ipynb` – Full notebook with data loading, preprocessing, sentiment modeling, and visualizations
- `data/Reviews.csv` – Not included; must be downloaded from Kaggle

## How to Run
1. Clone the repository:
```

git clone [https://github.com/](https://github.com/)<your-username>/amazon-food-review-sentiment.git
cd amazon-food-review-sentiment

```

2. Download the dataset:
- Go to https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews
- Download `Reviews.csv`
- Place it in the root folder or inside a `data/` directory

3. Install dependencies:
```

pip install -r requirements.txt

```

4. Run the notebook:
```

jupyter notebook amazon-food-sentiment.ipynb

```

## Requirements
See `requirements.txt` for the list of dependencies.

