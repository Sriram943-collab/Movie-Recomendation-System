# 🎬 Movie Recommendation System

## 🔖 Overview
This project is a Movie Recommendation System inspired by Netflix.  
It recommends similar movies based on the movie selected by the user using Machine Learning techniques.

The system uses a content-based filtering approach and a similarity matrix to find movies that are most similar to the selected movie.

Users can select a movie and instantly get recommended movies along with their posters through an interactive web application.

---

## 🔖 Features

✔️ Movie recommendation based on similarity  
✔️ Content-based filtering approach  
✔️ Instant movie suggestions  
✔️ Interactive web interface  
✔️ Dynamic movie poster display  
✔️ Simple and clean UI  
✔️ Fast recommendations

---

## 🔖 How It Works

1. User selects a movie from the dropdown list
2. The system finds the similarity score for that movie
3. Top similar movies are selected
4. Recommended movies are displayed
5. Posters are shown along with movie names

The similarity matrix is stored in a pickle file and loaded during runtime.

---

## 🔖 Project Structure

app.py → Streamlit application  
Recommendation Movie.ipynb → Code File 
tmdbdf.csv → Movie dataset  
requirements.txt → Required libraries

---

## 🔖 Technologies Used

Python  
Pandas  
NumPy  
Scikit-learn  
Streamlit

---

## 🔖 Dataset

Dataset used is based on the TMDB movie dataset.

The dataset contains movie titles and poster paths used for recommendations.

---

## 🔖 Machine Learning Approach

Content-Based Filtering

Similarity Matrix using Machine Learning

Movies are recommended based on similarity scores.

---

## 🔖 Deployment

The application is deployed using Hugging Face Spaces.

HuggingFace Link:
https://huggingface.co/spaces/SriRam8765/MovieRecomendationSystem

---

## 🔖 Author

Krishnasagarapu Sri Ram
