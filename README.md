# Movie Recommendation System (Collaborative Filtering)

## 📌 Project Overview
A personalized movie recommendation engine built using **Singular Value Decomposition (SVD)**. The system predicts user ratings for movies they haven't seen by uncovering latent features in user-item interactions.

## 🛠️ Tech Stack
* **Language:** Python
* **Library:** Surprise (Scikit-Learn for Recommenders)
* **Dataset:** MovieLens 100k (943 users, 1682 movies)
* **Algorithm:** Matrix Factorization (SVD)

## 📊 Performance Metrics
* **RMSE (Root Mean Squared Error):** 0.9417
* **Logic:** The model interprets hidden "latent factors" (like genre affinity and director preference) to predict ratings with an average error of less than 1 star.

## 🚀 Key Features
* **User-Specific Top-N Recommendations:** Generates a ranked list of the top 10 movies a user is most likely to enjoy.
* **Cold-Start Handling:** Uses global mean ratings for users with insufficient history.
* **Human-Readable Output:** Mapping logic to convert internal dataset IDs into real movie titles (e.g., *L.A. Confidential*).

## 📂 Project Structure
* `recommendation_engine.ipynb`: Full pipeline from data loading to evaluation.
* `requirements.txt`: List of dependencies.
