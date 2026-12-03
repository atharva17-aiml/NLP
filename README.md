# NLP Text Analysis Projects

## Projects

### 1. Text Preprocessing and Word Cloud Visualization
**Notebook:** `Text_Preprocessing_WordCloud.ipynb`

- Uses sample customer reviews.
- Converts text to lowercase and removes URLs, punctuation, numbers, and English stopwords.
- Tokenizes text using NLTK.
- Generates a Word Cloud.
- Displays the 10 most frequent words in a bar chart.

### 2. Named Entity Recognition Using spaCy
**Notebook:** `Named_Entity_Recognition.ipynb`

- Uses sample news headlines.
- Extracts named entities such as people, organizations, locations, dates, and monetary values.
- Displays entity labels and descriptions.
- Visualizes entities with spaCy displaCy.
- Plots the distribution of entity categories.

## Technologies

- Python
- Pandas
- NLTK
- spaCy
- WordCloud
- Matplotlib
- Jupyter Notebook / Google Colab


```bash
jupyter notebook
```
## Repository structure

```text
nlp-text-analysis-projects/
├── Text_Preprocessing_WordCloud.ipynb
├── Named_Entity_Recognition.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Dataset

Both notebooks currently use small sample datasets embedded directly in the code. No external dataset file is required.

For more meaningful analysis, replace the sample reviews or headlines with a larger real-world dataset.

## Learning outcomes

- Understand basic text cleaning and tokenization.
- Remove stopwords from text.
- Analyze word frequencies.
- Generate Word Cloud visualizations.
- Extract and classify named entities using a pretrained spaCy model.
