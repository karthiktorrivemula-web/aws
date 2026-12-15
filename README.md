

📧 Email Spam Detection Using Machine Learning

📌 Project Overview

Email Spam Detection is a Machine Learning project that identifies whether an email or message is Spam or Not Spam (Ham).

The system uses Natural Language Processing (NLP) and Machine Learning algorithms to classify emails based on their text content.

🎯 Objectives

- Identify spam and legitimate emails.
- Reduce unwanted messages.
- Apply Machine Learning techniques to text classification.
- Improve email filtering accuracy.

🛠️ Technologies Used

- Python
- Machine Learning
- Natural Language Processing (NLP)
- Pandas
- NumPy
- Scikit-learn
- TF-IDF Vectorizer
- Logistic Regression

⚙️ Project Workflow

1. Collect the email spam dataset.
2. Load the dataset using Pandas.
3. Clean and preprocess the text.
4. Remove unnecessary words and symbols.
5. Convert text into numerical features using TF-IDF.
6. Split the dataset into training and testing sets.
7. Train the Logistic Regression model.
8. Evaluate the model performance.
9. Predict whether an email is Spam or Ham.

📂 Project Structure

Email-Spam-Detection/
│
├── dataset/
│   └── spam.csv
│
├── spam_detection.py
├── requirements.txt
└── README.md

📦 Installation

Install the required libraries:

pip install pandas numpy scikit-learn

▶️ How to Run

1. Download or clone this repository.
2. Open the project in VS Code.
3. Install the required libraries.
4. Make sure the dataset is available.
5. Run the Python program.

python spam_detection.py

📊 Machine Learning Algorithm

Logistic Regression

Logistic Regression is used to classify emails into two categories:

- Spam – Unwanted or suspicious messages.
- Ham – Normal and legitimate messages.

📈 Model Evaluation

The model can be evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

🚀 Future Enhancements

- Develop a user-friendly web interface.
- Integrate real-time email classification.
- Improve performance using advanced ML algorithms.
- Add more training data.

👨‍💻 Author

Karthik Torrivemula

B.Tech – Computer Science and Engineering

📜 License

This project is developed for educational and learning purposes.