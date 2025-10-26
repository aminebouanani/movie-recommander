# Movie Recommender System

This is a movie recommender system that suggests similar movies. It uses a pre-trained model and fetches movie data and posters from The Movie Database (TMDB) API.

## Setup and Installation

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/YOUR_USERNAME/movie-recommander.git
    cd movie-recommander
    ```
    *Note: Cloning this repository requires Git LFS to be installed.*

2.  **Create a virtual environment and install dependencies:**
    ```sh
    python -m venv venv
    .\venv\Scripts\activate
    pip install -r requirements.txt
    ```

3.  **Set up your API Key:**
    - Get a free API key from [https://www.themoviedb.org/](https://www.themoviedb.org/).
    - Create a file named `.env` in the root of the project folder.
    - Add your API key to the file like this: `TMDB_API_KEY="YOUR_API_KEY_HERE"`

## How to Run

(Add your instructions here. For example: `python main.py`)