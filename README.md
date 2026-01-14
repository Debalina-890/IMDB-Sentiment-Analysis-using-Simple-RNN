# IMDB Sentiment Analysis using Simple RNN

## 📌 Project Overview

This project focuses on building and training a **Simple Recurrent Neural Network (RNN)** model to perform **sentiment analysis** on the **IMDB Movie Reviews dataset**. The model classifies movie reviews as **positive** or **negative** based on the textual content of the reviews.

The IMDB dataset is a popular benchmark dataset in **Natural Language Processing (NLP)** and is commonly used for binary text classification tasks.

---

## 🧠 Model Description

* Uses a **Simple RNN** to learn sequential patterns in text data
* Text data is converted into numerical sequences
* Padding is applied to ensure uniform input length
* Final output layer predicts sentiment (positive or negative)

---

## 📂 Dataset

* **Dataset Name:** IMDB Movie Reviews Dataset
* **Data Type:** Text
* **Classes:**

  * Positive Reviews
  * Negative Reviews
* **Source:** Keras built-in IMDB dataset

---

## ⚙️ Project Workflow

1. Load the IMDB dataset
2. Preprocess text data (tokenization & padding)
3. Build the Simple RNN model
4. Train the model on training data
5. Evaluate the model on test data
6. Predict sentiment for new reviews

---

## 🧪 Model Evaluation

* Model performance is evaluated using **accuracy**
* Training and validation metrics are monitored across epochs

---

## 🛠️ Tech Stack

* **Programming Language:** Python
* **Deep Learning Framework:** TensorFlow / Keras
* **Libraries:**

  * NumPy
  * Pandas
  * TensorFlow
  * Keras
* **Model Type:** Simple Recurrent Neural Network (RNN)
* **Dataset:** IMDB Movie Reviews
* **Development Environment:** Jupyter Notebook

---

## 🚀 How to Run the Project

1. Clone or download the repository
2. Install the required dependencies
3. Open the Jupyter Notebook (`rnn.ipynb`)
4. Run all cells to train and evaluate the model

---

## 🔮 Future Enhancements

* Upgrade Simple RNN to **LSTM** or **GRU**
* Use pre-trained word embeddings (GloVe / Word2Vec)
* Perform hyperparameter tuning
* Deploy the model using Streamlit or Flask

---

## 👩‍💻 Author

**Debalina Jana**

---

## 📄 License

This project is intended for learning and educational purposes.
