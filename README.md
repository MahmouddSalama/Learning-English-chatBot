# Learning English ChatBot 🤖

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Flask](https://img.shields.io/badge/Framework-Flask-informational)](https://flask.palletsprojects.com/)
[![TensorFlow](https://img.shields.io/badge/Deep%20Learning-TensorFlow-orange)](https://www.tensorflow.org/)

A sophisticated AI-powered chatbot designed to assist users in learning English grammar and vocabulary. The project utilizes a hybrid approach combining **Cosine Similarity** for intent matching and a **Seq2Seq GRU Neural Network** for generating accurate, context-aware responses in Arabic.

---

## 📖 Table of Contents
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [How It Works](#-how-it-works)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## ✨ Features
- **Hybrid Intelligence**: Combines statistical similarity matching with deep learning generation.
- **Arabic Interface**: Specifically designed for Arabic speakers learning English.
- **Seq2Seq Architecture**: Uses Bidirectional GRUs for high-quality response generation.
- **RESTful API**: Built with Flask for easy integration into web or mobile applications.
- **Stemming Support**: Utilizes NLTK PorterStemmer for improved text normalization.

---

## 🛠 Tech Stack
- **Backend**: Python, Flask
- **Deep Learning**: TensorFlow, Keras
- **NLP**: NLTK, Scikit-learn
- **Data Handling**: Pandas, NumPy
- **Serialization**: Joblib

---

## 📂 Project Structure
```text
.
├── api.py                 # Flask API Entry point
├── deploy/
│   └── load_model.py      # Core logic for inference and similarity
├── weights/
│   ├── model.h5           # Trained GRU model weights
│   ├── tokenizer          # Tokenizer object for text processing
│   ├── vectorizer         # TF-IDF Vectorizer
│   └── question_vectors   # Pre-calculated vectors for fast similarity
├── data/
│   └── data.txt           # Chatbot Q&A dataset
├── model2.ipynb           # Training and experimentation notebook
└── requirements.txt       # Project dependencies
```

---

## 🚀 Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/MahmouddSalama/Learning-English-chatBot.git
   cd Learning-English-chatBot
   ```

2. **Create a virtual environment** (Recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

---

## 💻 Usage

1. **Start the Flask server**:
   ```bash
   python api.py
   ```
   The server will start at `http://127.0.0.1:5000/`.

2. **Make a Prediction**:
   Send a POST request to `/predict` with the key `txt` containing your question.
   
   **Example using cURL**:
   ```bash
   curl -X POST http://127.0.0.1:5000/predict -F "txt=ما هو الفرق بين a و an؟"
   ```

---

## 🧠 How It Works

1. **Similarity Check**: When a user asks a question, the system first transforms it into a TF-IDF vector and calculates the **Cosine Similarity** against known questions in the dataset.
2. **Intent Matching**: If a match is found with a score > 0.5, the system identifies the "canonical" version of the question.
3. **Response Generation**: The matched question is processed by the **Seq2Seq GRU model**, which generates the final answer based on its training.
4. **Fallback**: If no high-similarity match is found, the bot gracefully informs the user that it cannot understand the query.

---

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## ⚖️ License
Distributed under the MIT License. See `LICENSE` for more information.

---

## ✉️ Contact
**Mahmoud Salama** - [GitHub](https://github.com/MahmouddSalama)

Project Link: [https://github.com/MahmouddSalama/Learning-English-chatBot](https://github.com/MahmouddSalama/Learning-English-chatBot)

---
*Developed with ❤️ for the English learning community.*
