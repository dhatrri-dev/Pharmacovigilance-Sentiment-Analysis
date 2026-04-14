# Pharmacovigilance Analysis of Drug Reviews

A data science project focused on analyzing patient-reported drug reviews to identify patterns in adverse drug reactions (ADRs), safety signals, and sentiment trends in medication usage.

## Objective

The primary objective of this project is to perform extensive exploratory data analysis (EDA) and natural language processing (NLP) on drug review data. By correlating patient ratings with sentiment scores, the analysis aims to detect potential safety signals and identify drug categories with high frequencies of reported adverse effects.

## Dataset Description

The project utilizes the **Drug Review Dataset** (sourced from UC Irvine Machine Learning Repository), which includes:

- **drugName**: Name of the medication.
- **condition**: Medical condition treated.
- **review**: Patient-reported experience.
- **rating**: 10-star patient rating.
- **date**: Date of the review.

*Note: The dataset files `drugsComTrain_raw.csv` and `drugsComTest_raw.csv` are required for running the full analysis.*

## Methodology

1. **Exploratory Data Analysis (EDA)**: Investigated drug rating distributions and identified medications with the highest volume of reviews.
2. **Text Preprocessing**: Cleaned raw text by removing HTML entities, symbols, and stop-words. Applied lemmatization using NLTK and SpaCy to standardize the corpus.
3. **Sentiment Analysis**: Utilized VADER (Valence Aware Dictionary and sEntiment Reasoner) to generate polarity scores for drug reviews.
4. **ADR Signal Detection**: Analyzed the correlation between low patient ratings (≤4) and negative sentiment scores to isolate potential adverse reactions.

## Key Insights

- **Sentiment Correlation**: A strong positive correlation exists between patient ratings and average compound sentiment scores, validating the use of NLP for initial ADR screening.
- **Reporting Patterns**: Hormonal medications (e.g., Nexplanon, Etonogestrel) appeared frequently in low-rated reviews within this dataset, indicating a higher reporting of adverse experiences in these drug categories.
- **Data Skew**: The dataset shows a "J-shaped" distribution in ratings, with a high concentration of extremely positive and extremely negative reviews.

## Tech Stack

- **Languages**: Python 3.x
- **Libraries**: Pandas, NumPy, Matplotlib, Seaborn
- **NLP**: NLTK, SpaCy, VADER Sentiment, WordCloud

## Project Structure

- `Pharmacovigilance.ipynb`: Main analysis notebook.
- `README.md`: Project documentation.

## How to Run

1. **Clone the repository**:
   ```bash
   git clone https://github.com/dhatrri-dev/Pharmacovigilance-Sentiment-Analysis.git
   ```

2. **Install dependencies**:
   ```bash
   pip install pandas numpy matplotlib seaborn nltk spacy vaderSentiment wordcloud
   ```

3. **Run the Notebook**:
   Execute the Jupyter Notebook `Pharmacovigilance.ipynb`.

## Author

[dhatrri-dev](https://github.com/dhatrri-dev)

## License

This project is licensed under the MIT License.
