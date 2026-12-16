# ML2_Project
Predicting Long-Term Movie Performance Using Early Review Data : 
Sheryl Cheng, Angelia Loo, Sophia Shull

## Project Overview: 
IMDb ratings are a useful tool for movie fans to decide what to watch, but their reliability may depend on how much review data is available. As new reviews constantly influence ratings, we wanted to understand how early we can accurately predict a movie’s final IMDb rating and whether written reviews provide information that metadata and star ratings do not.

Our project uses IMDb movie metadata, star ratings, and written reviews across three genres: Adventure, Horror, and Animation. We evaluate prediction accuracy across different time windows to determine how much early review data is needed to accurately predict a movie’s final rating.

Models Implemented: Bayesian, LSTM, MLP

## Dataset:

The data used in this project comes from an [IMDb Movie Reviews](https://ieee-dataport.org/open-access/imdb-movie-reviews-dataset) dataset sourced from IEEE DataPort. The original dataset contains metadata and individual reviews for 1,150 movies across 17 genres. However, for the purposes of our investigation, we focused exclusively on three genres: Adventure, Horror, and Animation.

The dataset is organized into two folders containing movie metadata and textual review data. The `movies_per_genre` folder contains CSV files with metadata for movies organized by genre, while the `all_reviews_per_movie_raw` folder contains CSV files with reviews for each movie. All original movie review files are included in the repository, and we filter the data for movies belonging to the Adventure, Horror, and Animation genres later in the Jupyter Notebook. Once the dataset has been cleaned in the Jupyter Notebook, a new directory named `data/clean` will be created containing two CSV files: one with the metadata and another with the reviews required for our project.

## Installation

Required packages:

- `numpy`
- `pandas`
- `scipy`
- `scikit-learn`
- `matplotlib`
- `seaborn`
- `tensorflow`
- `jupyter`

## Usage

Open `project_file.ipynb` and run all cells from the top, in order.
