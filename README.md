# 🤖 CodeAlpha FAQ Chatbot

### Artificial Intelligence Internship – Task 2 | CodeAlpha

An intelligent **FAQ Chatbot** developed using Python and Natural Language Processing (NLP) as part of the CodeAlpha Artificial Intelligence Internship.

This project enables users to ask questions in natural language and receive relevant answers from a predefined FAQ knowledge base using text preprocessing, TF-IDF vectorization, and cosine similarity.

## 📌 Project Overview

Frequently Asked Questions (FAQs) provide useful information to users, but manually searching for answers can be time-consuming.

This project implements an NLP-based chatbot that automatically identifies the most relevant FAQ question based on the user's input and displays its corresponding answer.

The application features an interactive Gradio chat interface for simple and convenient communication.

## ✨ Features

- 🤖 Interactive FAQ Chatbot
- 📚 Predefined FAQ Knowledge Base
- 📝 Natural Language Text Processing
- 🔤 Text Tokenization and Cleaning
- 🛑 Stop-Word Removal
- 🌱 Stemming using NLTK
- 📊 TF-IDF Text Vectorization
- 🔍 Cosine Similarity-Based Question Matching
- 💬 Relevant Answer Retrieval
- ⚠️ Fallback Response for Unmatched Questions
- 🖥️ Interactive Gradio User Interface

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| NLTK | NLP preprocessing |
| Scikit-learn | TF-IDF and cosine similarity |
| Gradio | Interactive chatbot interface |
| Google Colab | Development and execution |

## ⚙️ How It Works

1. Collect frequently asked questions and their answers.
2. Preprocess FAQ questions using NLP techniques.
3. Tokenize the text and remove stop words.
4. Apply stemming to normalize words.
5. Convert FAQ questions into TF-IDF vectors.
6. Accept a question from the user.
7. Convert the user question into a TF-IDF vector.
8. Calculate cosine similarity between the user query and FAQ questions.
9. Identify the closest matching question.
10. Display the corresponding answer through the chatbot interface.

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/CodeAlpha_FAQChatbot.git
```

### Step 2: Open Google Colab

Visit:

https://colab.research.google.com/

### Step 3: Upload the Notebook

Upload `CodeAlpha_Task2_FAQ_Chatbot_Colab.ipynb` to Google Colab.

### Step 4: Install Dependencies

```python
!pip install gradio scikit-learn nltk
```

### Step 5: Run the Notebook

Execute all cells from top to bottom.

### Step 6: Launch the Chatbot

Open the generated Gradio URL and start asking questions.


## 💡 Example Questions

- What is Python?
- How do I install Python?
- What is Machine Learning?
- Explain NLP.
- What is a Python dictionary?
- How do I create a chatbot?

## 🎯 Learning Outcomes

- Understanding Natural Language Processing
- Text preprocessing and normalization
- Working with NLTK
- TF-IDF feature extraction
- Cosine similarity-based information retrieval
- Building interactive chatbot applications
- Developing AI projects using Google Colab
- Managing projects using GitHub

## 🔮 Future Enhancements

- Expand the FAQ knowledge base
- Add support for more topics
- Integrate advanced NLP models
- Implement multilingual chatbot support
- Add conversation history
- Improve matching accuracy
- Connect the chatbot to a database

## 👨‍💻 Internship Details

**Organization:** CodeAlpha

**Domain:** Artificial Intelligence

**Task:** Task 2 – Chatbot for FAQs

**Project Type:** NLP-Based Chatbot

## 📜 Acknowledgment

Developed as part of the CodeAlpha Artificial Intelligence Internship program to gain practical experience in NLP, information retrieval, and interactive chatbot development.
