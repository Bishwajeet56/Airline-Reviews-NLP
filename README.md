# NLP-driven Analysis of Airline Reviews ✈️

This project applies **Natural Language Processing (NLP)** techniques to analyze over **23,000 airline reviews**.  
The workflow includes **entity recognition, abstractive summarization, sentiment analysis, and visualization**.

---

## Project Overview
- Processed an airline-reviews dataset of over **23,000 entries** with **spaCy** to extract and visualize **named entities** (via displaCy) and computed **top-10 entity frequencies**.  
- Generated **one-line abstractive summaries** for reviews using **BART (facebook/bart-large-cnn)** after lemmatization and stopword removal.  
- Ran **VADER sentiment analysis** on all reviews; labeled them as **Positive / Neutral / Negative**, plotted **label distribution** and **compound-score histogram**.  
- Built **word clouds** for each sentiment class and identified the **top-5 most positive/negative reviews** by sentiment score.  


## Tech Stack
- **Python**  
- **spaCy** (NER, entity visualization)  
- **Transformers (Hugging Face BART)**  
- **NLTK - VADER Sentiment**  
- **Matplotlib / Seaborn / WordCloud**  


## Key Visuals
- Entity frequency bar plots  
- Word clouds for Positive, Neutral, Negative reviews  
- Sentiment score distribution histograms  

