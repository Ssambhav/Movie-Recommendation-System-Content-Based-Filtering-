
# 🎬 Movie Recommendation System (Content-Based)

This project is a **Content-Based Movie Recommendation System** that suggests similar movies based on **movie description, genres, keywords, cast, and director**.

It uses **CountVectorizer** for text vectorization and **Cosine Similarity** to find similar movies.

---

## 📌 Dataset Download (Important)

⚠️ Due to GitHub file size limit (25MB), the dataset is not uploaded in this repository.

Download the dataset from Kaggle using the link below:

🔗 [https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata)

After downloading, place these two files in the project folder:

* `tmdb_5000_movies.csv`
* `tmdb_5000_credits.csv`

---

## 🛠 Project Workflow (Simple Explanation)

1. Load TMDB movies and credits dataset
2. Merge both datasets and keep important columns
3. Create a combined **tags** feature (overview + genres + keywords + cast + director)
4. Convert tags into vectors using **CountVectorizer (5000 features)**
5. Compute similarity between movies using **Cosine Similarity**
6. Recommend **Top 5 similar movies** based on similarity score

---

## 🚀 Features

* Content-based movie recommendations
* Uses Cosine Similarity for accurate similarity matching
* Works on TMDB dataset (~4800 movies)
* Provides Top 5 movie suggestions for any selected movie

---

## 📦 Technologies Used

* Python
* Pandas, NumPy
* Scikit-learn
* CountVectorizer
* Cosine Similarity

---

## ▶️ How to Run

1. Install required libraries:

```bash
pip install -r requirements.txt
```

2. Run the notebook to generate model files:

* `movie_list.pkl`
* `similarity.pkl`

3. Run the application:

```bash
streamlit run app.py
```

---

## 📌 Output Example

Input: **Avatar**
Output: 5 similar movies recommended based on content similarity.

---

If you want, I can also generate a **requirements.txt** file content for your project.
