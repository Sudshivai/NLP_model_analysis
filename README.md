# Text Classification Project: NLP Assignment 2

This project explores various machine learning and deep learning models for text classification on two different datasets. The first dataset involves multi-label classification, while the second focuses on multi-class classification.

## Team Members

- Sudarshan Shivashankar (AI22BTECH11027)

## Project Structure

- `NLP_hw2_data_1.ipynb`: Jupyter notebook for multi-label classification on Dataset 1.
- `NLP_hw2_data_2.ipynb`: Jupyter notebook for multi-class classification on Dataset 2.
- `nlp_report.pdf`: A detailed report summarizing the methodology, models, results, and analysis for both datasets.
- `Dataset-1.xlsx`: The first dataset used for multi-label classification (not included in the directory).
- `Dataset-2.csv`: The second dataset used for multi-class classification (not included in the directory).

## Dataset 1: Multi-Label Classification

### Objective

To classify text into multiple categories from a predefined set of labels: `Computer Science`, `Physics`, `Mathematics`, `Statistics`, `Quantitative Biology`, and `Quantitative Finance`.

### Methodology

1.  **Data Preprocessing:**
    -   The text is cleaned by removing numbers, punctuation, and stopwords, followed by lemmatization.
    -   The data is split into training (50%), validation (20%), and testing (30%) sets.

2.  **Models Implemented:**
    -   **Logistic Regression with TF-IDF:** A multi-label logistic regression model implemented from scratch with batch gradient descent.
    -   **TextCNN:** A Convolutional Neural Network designed for text classification.
    -   **Naive Bayes with TF-IDF:** A custom Naive Bayes classifier with TF-IDF features.
    -   **BiLSTM with Word2Vec:** A Bidirectional Long Short-Term Memory network using pre-trained Word2Vec embeddings.

### Results

The performance of the models was evaluated using Micro-F1 Score, Macro-F1 Score, and Hamming Loss. The BiLSTM model performed the best overall, demonstrating its effectiveness in capturing the contextual nuances of the text.

| Model                | Micro-F1 Score | Macro-F1 Score | Hamming Loss |
| -------------------- | -------------- | -------------- | ------------ |
| Logistic Regression  | 0.81           | 0.67           | 0.0773       |
| Text CNN             | 0.79           | 0.60           | 0.0882       |
| Naive Bayes          | 0.76           | 0.55           | 0.1023       |
| Deep Neural Network (Bi-LSTM) | 0.83           | 0.69           | 0.0754       |


## Dataset 2: Multi-Class Classification

### Objective

To classify text into a single category (Domain) from a set of predefined domains.

### Methodology

1.  **Data Preprocessing:**
    -   Text is cleaned by converting to lowercase, removing non-alphanumeric characters and stopwords.
    -   A custom stratified split is used to divide the data by domain into training (50%), validation (20%), and testing (30%) sets.

2.  **Models Implemented:**
    -   **Logistic Regression (with TF-IDF):** A simple and fast baseline model.
    -   **Naïve Bayes (with TF-IDF):** An efficient model for high-dimensional sparse data.
    -   **BiLSTM (with Word2Vec):** To capture contextual dependencies in the text.
    -   **TextCNN (with Word2Vec):** To capture local patterns in the text.

### Results

The models were evaluated based on their validation and test accuracy.

| Model                | Validation Accuracy | Test Accuracy |
| -------------------- | ------------------- | ------------- |
| Logistic Regression  | 99.74%              | 99.58%        |
| Naïve Bayes          | 97.83%              | 97.46%        |
| BiLSTM               | 94.00%              | 88.49%        |
| TextCNN              | 98.60%              | 98.56%        |

### Conclusion

For the multi-class classification task, Logistic Regression and TextCNN provided the best performance. The choice between them would depend on the trade-off between interpretability (favoring Logistic Regression) and the ability to capture local patterns (favoring TextCNN).

## How to Run

1.  Ensure you have Python and the required libraries installed. The necessary libraries are listed at the top of each Jupyter notebook.
2.  Place the datasets (`Dataset-1.xlsx` and `Dataset-2.csv`) in the same directory as the notebooks.
3.  Run the cells in the Jupyter notebooks (`NLP_hw2_data_1.ipynb` and `NLP_hw2_data_2.ipynb`) to reproduce the results.
