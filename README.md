# 🧠 Resume Screening System using AI & NLP

This project implements an **AI-based Resume Screening System** to automatically evaluate and rank resumes based on how well they match a given job description. It aims to streamline the hiring process by reducing manual effort and improving candidate selection accuracy.

---

## 📌 Objective

To build an intelligent and scalable system that:
- Parses resumes using NLP techniques.
- Extracts meaningful features like skills, experience, education.
- Compares resumes with job descriptions.
- Ranks candidates based on relevance scores.

---

## 📂 Files Included

- `Resume_Screening_System.ipynb` - Main Colab notebook with all code.
- `README.md` - This documentation file.
- `analyze.md` *(optional)* - Contains insights, visualizations, or evaluation metrics.
- Sample data files (if uploaded): resume PDFs, CSV of job descriptions, etc.

---

## ⚙️ Technologies Used

- **Programming Language**: Python 3.x
- **Libraries**:
  - `pandas`, `numpy` - for data handling
  - `nltk` / `spaCy` - for text processing and NLP
  - `scikit-learn` - for vectorization and similarity scoring
  - `matplotlib`, `seaborn` *(optional)* - for visualizations
- **Platform**: Google Colab (Jupyter Notebook interface)

---

## 🔍 Methodology

### 1. **Data Collection**
- Resumes in text/PDF format are collected.
- Job descriptions are input as text.

### 2. **Preprocessing**
- Tokenization, stopword removal, lemmatization.
- Convert resumes and job descriptions to clean text.

### 3. **Feature Extraction**
- Convert text to vectors using `TF-IDF` or `CountVectorizer`.
- Extract named entities like skills, tools, education keywords.

### 4. **Matching Algorithm**
- Compute cosine similarity between resume vector and job vector.
- Assign a **relevance score** between 0 to 1.

### 5. **Ranking**
- Resumes are ranked in descending order of similarity score.
- Top-ranked candidates are selected as the most relevant.

---

## ✅ Output

- Tabular output of candidate names with their similarity scores.
- Optional visualizations: score distribution, skill match trends.
- Export option to download ranked results as `.csv`.

---

## 🧠 Future Improvements

- Add support for different job roles and industries.
- Integrate with LinkedIn or job portals via API.
- Enhance with GPT or LLM-based embeddings (e.g., OpenAI, SBERT).
- Web or mobile frontend for recruiter usability.

---

## 📌 How to Use

1. Upload resumes and job descriptions in the notebook.
2. Run the code cell-by-cell in Google Colab.
3. View ranked results and download them if needed.
4. Customize scoring weights or models as needed.

---

## 🤝 Contribution

Feel free to fork this repo and enhance it. Pull requests are welcome for improvements like:
- Adding pre-trained models
- Parsing more resume formats
- Making it a web app with Flask or Streamlit

---

## 👨‍💻 Author

Developed by: Bandam Navadeep Reddy
Program: B.Tech CSE, Woxsen University
Course: Machine Learning

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
