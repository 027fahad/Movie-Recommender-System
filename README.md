# Movie-Recommender-System
🎬 Movie Recommender System

A Movie Recommender System built using Machine Learning that suggests movies similar to the one selected by the user. This project uses Content-Based Filtering and recommends movies by calculating similarity between movie features such as genres, keywords, cast, and overview.

📌 Project Overview

Finding a good movie to watch can be time-consuming. This system helps users by recommending movies based on their interests.
When a user enters/selects a movie name, the model finds the most similar movies and displays the Top 5 recommendations.

✅ Recommendation is done using:

Text Feature Extraction
Vectorization
Cosine Similarity

🚀 Features

✅ Content-based movie recommendation
✅ Provides Top 5 similar movies
✅ Uses cosine similarity for accurate recommendations
✅ Handles movie search easily
✅ Can be deployed with Streamlit Web App (optional)

🧠 Recommendation Technique Used
✅ Content-Based Filtering

This method recommends movies by comparing the features of movies rather than using user ratings.

It recommends movies based on similarity between:

Genres
Cast
Keywords
Director
Overview

📂 Dataset Information

This project uses the TMDB (The Movie Database) dataset.

📌 Dataset contains details like:

Movie Title

Genres
Cast
Crew
Keywords
Overview
Popularity & Rating

✅ Common dataset files used:

tmdb_5000_movies.csv
tmdb_5000_credits.csv

🛠️ Tech Stack Used

Python
Pandas
NumPy
Scikit-learn
NLTK (optional for text processing)

Streamlit (for web interface)
📸 Output Screenshots

📌 Add your output screenshots here after running your project.

Example Format:

✅ Home Page

✅ Movie Recommendations

⚠️ Note: Create a folder named screenshots/ and upload your screenshots inside it.

📌 Project Workflow

1.Load the TMDB datasets

2.Merge movie and credits data

3.Select important columns

4.Data cleaning and feature engineering

5.Convert text data into vectors using CountVectorizer

6.Calculate similarity using Cosine Similarity

7.Recommend top similar movies based on input
