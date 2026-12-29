# 🎬 Movie Recommender using Collaborative Filtering

**👩‍💻 Author:** Adrija Kundu  
**🎓 Course:** CSE, 5th Semester

A movie recommender built on the MovieLens 100K dataset (943 users, 1,682 movies, 100,000 ratings).

## 🎯 Problem Definition

Movie preferences span many genres and hidden tastes, so simple genre matching often misses them. This project uses Matrix Factorization with Singular Value Decomposition (SVD) on a sparse User-Item matrix to predict unseen ratings and recommend top-N movies to existing and new users.

## 🧠 Methods

- **Collaborative filtering (SVD):** learns taste patterns from all users' ratings
- **Content-based filtering:** matches movie genres to the user's likes
- **Hybrid:** 60% collaborative + 40% content

## 🛠️ Tech Stack

Python, pandas, numpy, scikit-learn, matplotlib, seaborn, Flask, Jupyter Notebook / Google Colab

## 📁 Files

| File | What it is |
|---|---|
| `Movie_Recommendation_System.ipynb` | All the code, graphs and interpretations, including the web app code |
| `Movie_Ratings.xlsx` | Dataset |
| `README.md` | This file |

## 🚀 How to Run

1. Keep the notebook and `Movie_Ratings.xlsx` in the same folder.
2. Install the libraries:
```
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl flask jupyter
```
3. Open the notebook and run all cells:
```
jupyter notebook Movie_Recommendation_System.ipynb
```
Running it creates `model.pkl` and `app.py`.

4. To start the web app, run `python app.py` and open http://localhost:5000

On Google Colab, upload the notebook, run all cells and choose `Movie_Ratings.xlsx` when asked.

## 🔄 Workflow

1. Load and explore the data
2. Clean it: remove unusable movies, merge 18 duplicate titles, drop movies with fewer than 10 ratings and users with fewer than 20
3. Build the User-Item matrix and mean-centre each user's ratings
4. Train SVD and choose the number of factors (k = 10)
5. Recommend movies for existing and new users
6. Build the content-based and hybrid models
7. Serve recommendations through the web app

## 📊 Results

20% of the ratings were held out for testing (lower RMSE is better).

| Model | RMSE |
|---|---|
| User-average baseline | 1.0391 |
| SVD (k = 10) | **0.9797** |

SVD improves on the baseline by about 5.7%. Content-based and hybrid lists were not scored.

## ⚠️ Limitations

- New users with few ratings get very similar predicted scores
- If a new user gives every movie the same rating, collaborative filtering has no signal
- Movies with no ratings cannot be recommended by collaborative filtering
- k was chosen on the test set, so the RMSE is slightly optimistic
- Hybrid weights were set by hand
- Content-based filtering uses only genres, and the data is from the 1990s

## 🗂️ Dataset

MovieLens 100K from GroupLens. F. Maxwell Harper and Joseph A. Konstan (2015), *The MovieLens Datasets: History and Context*, ACM TiiS.
