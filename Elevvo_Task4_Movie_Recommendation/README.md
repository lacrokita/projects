# Movie Recommendation System
### Content-Based Filtering with Genre Features

**Internship Project — Elevvo**

A Python-based movie recommendation system that identifies films with similar genre profiles using multi-hot genre encoding and cosine similarity. The project also implements a popularity-based baseline to compare recommendation strategies.

> **Author:** [Ahmed Hisham]  
> **Contact:** [lacrokita4@gmail.com]  
> **Program:** Elevvo Internship

## Project Overview

The system recommends movies based on genre similarity. Each movie is represented by a binary vector of its genres, and cosine similarity is used to rank candidate movies against a selected title.

### Key Features

- Loads and inspects the movie ratings dataset with pandas.
- Parses JSON-formatted genre values into Python lists.
- Handles missing, malformed, and empty genre values.
- Encodes genres using `MultiLabelBinarizer` with a sparse feature matrix.
- Calculates cosine similarity to identify similar movies.
- Returns up to five recommendations per selected title.
- Excludes the selected title from its own recommendations.
- Applies a minimum eligibility threshold of **100 votes**.
- Ranks content-based recommendations by similarity, then rating.
- Compares genre-based recommendations with a popularity-only baseline.

## Dataset

- **Dataset:** [DropTheHQ/movie-ratings](https://huggingface.co/datasets/DropTheHQ/movie-ratings)
- **File:** `movie-ratings.csv`
- **Required columns:** `name`, `genres`, `rating`, `vote_count`
- **Attribution:** DropTheHQ / DropThe.org
- **License:** The internship task brief identifies the dataset as **CC BY 4.0**. Review the dataset page for the provider's current license and attribution requirements before redistribution.

The dataset includes aggregate movie ratings and vote counts. It does not provide individual users' viewing histories, ratings, or preferences.

## Recommendation Method

### 1. Genre parsing
The `genres` field contains JSON-formatted lists. These values are parsed into Python lists. Missing or invalid values are converted to empty lists.

### 2. Feature encoding
`MultiLabelBinarizer` converts the genre lists into a sparse binary matrix. Each column represents one genre.

### 3. Similarity calculation
Cosine similarity compares the selected movie's genre vector with the vectors of all movies in the dataset.

### 4. Candidate filtering and ranking
A candidate must:
- Have at least 100 votes.
- Have at least one valid genre.
- Not have the same title as the selected movie.

Candidates are ranked by:
1. Cosine similarity — descending.
2. Average rating — descending.

If fewer than five eligible candidates are available, the function returns the available results.

## Bonus: Popularity-Based Baseline

The baseline uses the same eligibility rules but ranks candidates by:
1. Vote count — descending.
2. Average rating — descending.

This provides a simple comparison between genre relevance and overall popularity.

## Example Movies

The notebook demonstrates recommendations for:
- `The Dark Knight`
- `Inception`
- `Interstellar`

Run all notebook cells to generate the recommendation tables and the content-based vs. popularity-based comparisons.

## Project Structure

```text
movie-recommendation-system/
├── data/
│   └── movie-ratings.csv       # Download separately
├── Movie_Recommendation_System.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation and Usage

### 1. Clone or download this project

```bash
git clone <your-repository-url>
cd movie-recommendation-system
```

### 2. Create and activate a virtual environment (recommended)

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS / Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Download the dataset

Download `movie-ratings.csv` from the [Hugging Face dataset page](https://huggingface.co/datasets/DropTheHQ/movie-ratings) and place it in the `data/` directory.

### 5. Run the notebook

```bash
jupyter notebook Movie_Recommendation_System.ipynb
```

Run all cells from top to bottom.

## Limitations

- **Not personalized:** No individual user interaction data is available.
- **Genre-only representation:** Similarity is based on genre labels, not plot, cast, director, or semantic content.
- **Broad genre categories:** Two movies can receive a high similarity score even if their stories and audiences differ.
- **Popularity bias in baseline:** Vote count favors widely known movies and does not measure relevance to the selected title.
- **Similarity interpretation:** A score of `1.0` means the encoded genre vectors match exactly; it does not imply that two films are identical in overall content or quality.

## Technologies

- Python
- pandas
- scikit-learn
- Jupyter Notebook

## Credits

Dataset provided by **DropTheHQ / DropThe.org**:  
https://huggingface.co/datasets/DropTheHQ/movie-ratings

This project was prepared as part of the **Elevvo Internship**. Please preserve the dataset provider's attribution and comply with the dataset's license terms when sharing the work.
