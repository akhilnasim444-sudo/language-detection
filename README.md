# 🌍 Language Detection Using Machine Learning

## 📌 About the Project

Language Detection Using Machine Learning is a Python-based project that automatically identifies the language of a given text using Machine Learning and Natural Language Processing (NLP). The project uses the **Multinomial Naive Bayes algorithm** to classify text into its corresponding language.

The model learns patterns from a multilingual dataset and predicts the language of new text inputs. It provides a simple and efficient approach to automatic language identification.

## 🎯 Objectives

- Automatically detect the language of text.
- Apply machine learning techniques to text classification.
- Understand Natural Language Processing concepts.
- Improve the speed and accuracy of language identification.
- Build a reliable multilingual text classification model.

## 🚀 Features

- Automatic language detection.
- Supports multiple languages available in the dataset.
- Uses the Multinomial Naive Bayes algorithm.
- Text feature extraction using CountVectorizer.
- Efficient text classification.
- Predicts languages from new text inputs.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Dataset handling |
| NumPy | Numerical operations |
| Scikit-learn | Machine learning |
| CountVectorizer | Text feature extraction |
| Multinomial Naive Bayes | Language classification |
| Jupyter Notebook | Development environment |

## 📂 Dataset Information

- Dataset: Language Detection Dataset
- Total Records: 10,337
- Input Feature: Text
- Target Feature: Language
- Training Data: 80%
- Testing Data: 20%

## ⚙️ Project Workflow

1. Import the required Python libraries.
2. Load the language detection dataset.
3. Separate the text and language columns.
4. Split the dataset into training and testing sets.
5. Convert text into numerical features using CountVectorizer.
6. Train the Multinomial Naive Bayes model.
7. Evaluate the model using test data.
8. Predict the language of new text inputs.

## 📊 Model Performance

The project uses the Multinomial Naive Bayes classification algorithm.

**Test Accuracy: 98.26%**

The model achieved approximately 98.26% accuracy on the test dataset using an 80:20 train-test split.

## 💻 Example Prediction

**Input:**
```python
text = ["Jimmy Kimmel renueva su contrato con ABC"]
```

**Output:**
```python
['Spanish']
```

## 📁 Project Structure

```text
Language-Detection/
│
├── language detection .ipynb
├── Language Detection.csv
└── README.md
```

## ▶️ How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/your-username/Language-Detection.git
```

2. Navigate to the project folder:

```bash
cd Language-Detection
```

3. Install the required libraries:

```bash
pip install pandas numpy scikit-learn jupyter
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `language detection .ipynb` and run the cells.

**Note:** Place the dataset in the appropriate location and update the CSV file path in the notebook before running it.

## 🌐 Applications

- Language identification systems.
- Multilingual chatbots.
- Translation applications.
- Text classification.
- Social media text analysis.
- Automated document processing.

## 🔮 Future Enhancements

- Support additional languages.
- Develop a web-based user interface.
- Improve classification performance.
- Integrate deep learning techniques.
- Build a real-time language detection application.

## 👨‍💻 Author

**Akhil Nasim**

## 📜 License

This project is created for educational and learning purposes.

---

⭐ If you find this project useful, consider giving this repository a star!
