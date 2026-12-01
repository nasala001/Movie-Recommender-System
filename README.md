🎬Movie Recommender System
- A learning-based movie recommender built with python and streamlit. Pick a movie and the app suggests 5 similar titles along with their posters.

**Live Demo**
  
  https://project-nasala.streamlit.app/
  
**Built for learning and Demonstration purposes**


**What it does**
-You select a movie from a dropdown of about 4800 titles. The app compares it with every other movie using it genres,keywords,top casts, director and plot overview, then shows 5 closest matches with their posters.


**Dataset**

-> extracted from kaggle.

-> TMDB 5000 Movie Dataset


**Tools used**

1.Jupyter Notebook-> For trial and error, data preprocessing and cleanning.

2.Pandas->Loading,merging,cleaning and reshaping the tabular data.

3.NLTK-> stemming, to reduce words to their root from before counting them.

4.Scikit-learn->CountVectorizer for turning text into numbers, and cosine similarity for comparing movies.

4.Streamlit-> Builds the web interface in pure python, with no HTML, CSS or JS.

5.Pycharm

6.TMDB API-> supplies the movie posters.

7.Streamlit community cloud->for deployment.


**Project Structure**

Movie-Recommender-System/

├── app.py                  # Streamlit application

├── movie_dict.pkl           # Processed movie data

├── requirements.txt         # Project dependencies

└── README.md                # Project documentation





