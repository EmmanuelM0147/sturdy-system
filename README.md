# Hate Speech Detection Project

## Project Overview
This project focuses on the preprocessing and exploratory data analysis of a Twitter dataset for hate speech detection. The goal is to clean and prepare textual data to make it suitable for machine learning models, and to gain insights into the most frequent words present in the dataset after cleaning.

## Dataset
The dataset used is `twitter.csv`, which contains Twitter tweets labeled as either non-hate speech (0) or hate speech (1). It includes the following columns:
- `id`: Unique identifier for each tweet.
- `label`: Target variable, indicating hate speech (1) or non-hate speech (0).
- `tweet`: The raw text of the tweet.

### Data Characteristics
- **Shape**: (21602, 3)
- **No Missing Values**: All columns are complete.
- **Label Distribution**:
  - `0` (Non-hate speech): 20,109 tweets
  - `1` (Hate speech): 1,493 tweets

## Text Preprocessing Steps
Before analysis and model training, the raw tweet text undergoes several preprocessing steps:
1.  **Lowercasing**: All text is converted to lowercase to ensure consistency.
2.  **Tokenization**: Tweets are broken down into individual words or tokens.
3.  **Stopword Removal**: Common words that carry little meaning (e.g., 'a', 'the', 'is') are removed.
4.  **Punctuation & Special Character Removal**: Punctuation, symbols like '@' and '#', and non-alphabetic characters are removed.
5.  **Lemmatization**: Words are reduced to their base or dictionary form (lemma) to standardize different inflections of a word (e.g., 'running', 'runs', 'ran' all become 'run'). This is preferred over stemming for linguistic accuracy.

These steps are encapsulated in a `preprocess_text` function, which is applied to the entire dataset to create a `cleaned_tweet` column containing lists of processed tokens.

## Exploratory Data Analysis (EDA)
After preprocessing, EDA was performed to understand the cleaned text data:
-   **Most Frequent Words**: The top 20 most frequent words were identified and displayed in a table and a bar chart. This helps in understanding the common themes and words in the cleaned dataset.
-   **Word Cloud**: A word cloud visualization was generated to provide a visual representation of word frequencies.
-   **Comparison with/without Stopword Removal**: An analysis was conducted to demonstrate the impact of stopword removal on vocabulary size, showing a significant reduction in unique words when stopwords are removed, leading to a more focused vocabulary for analysis.

## Key Findings
-   The dataset is imbalanced, with significantly more non-hate speech samples than hate speech samples.
-   Preprocessing steps effectively clean the text, removing noise and normalizing words.
-   Lemmatization was found to be more effective than stemming for maintaining word meaning.
-   Stopword removal considerably reduces vocabulary size, highlighting more content-rich words.
