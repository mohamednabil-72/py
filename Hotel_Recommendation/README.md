# Hotel Recommendation System

A content-based hotel recommendation system built with Python. The
project follows the same general workflow as the movie recommendation
tutorial, adapted to hotel data.

## Project Overview

The system recommends hotels that are similar to a hotel selected by the
user. It compares hotel information such as location, star rating,
amenities, descriptions, and review-related text.

## Workflow

1.  **Import libraries** --- use Pandas, Hugging Face `datasets`, and
    scikit-learn.
2.  **Load the dataset** --- load the `hotels`, `hotel_details`, and
    `hotel_amenities` configurations.
3.  **Merge the data** --- join hotel details and grouped amenities to
    the main hotels table using `hotelId`.
4.  **Explore the data** --- inspect columns, data types, sample
    records, and missing values.
5.  **Clean the data** --- remove duplicate hotels, fill missing text
    values, and reset the index.
6.  **Select features** --- keep the hotel fields needed for similarity
    comparisons.
7.  **Create tags** --- combine location, star rating, amenities,
    descriptions, and review text into one text field for each hotel.
8.  **Vectorize the tags** --- use `CountVectorizer` to convert text
    into numerical feature vectors.
9.  **Calculate similarity** --- use cosine similarity to compare hotel
    vectors.
10. **Recommend hotels** --- find the five most similar hotels,
    excluding the selected hotel itself.
11. **Test the system** --- display available hotels and run a
    recommendation example.

## Recommendation Method

This project uses **content-based filtering**:

-   `CountVectorizer` converts each hotel's combined text (`tags`) into
    a numerical vector.
-   `cosine_similarity` calculates similarity between every pair of
    hotel vectors.
-   The recommendation function sorts similarity scores in descending
    order and returns the top five other hotels.

The similarity score reflects overlap in the text features used by the
model. It is not a hotel quality score, booking ranking, or guarantee of
personal preference.

## Main Libraries

-   **Pandas** --- data loading, cleaning, grouping, and merging.
-   **Hugging Face Datasets** --- loading the dataset.
-   **scikit-learn** --- text vectorization and cosine similarity.

## Dataset

**Hotels in 60 Major Cities** by Happy Endpoint.

-   Hugging Face dataset:
    https://huggingface.co/datasets/happyendpoint/hotels-in-60-major-cities
-   License stated on the dataset page: CC BY 4.0.
-   The project loads the `hotels`, `hotel_details`, and
    `hotel_amenities` configurations.

Please review the dataset page and comply with its attribution and
license terms when redistributing the dataset or derived materials.

## Project Scope and Limitations

-   The recommendations are based on the available text fields, not live
    prices, availability, distance calculations, or current user
    reviews.
-   The current implementation returns five similar hotels.
-   The dataset is a fixed dataset; recommendations do not update
    automatically when hotel information changes.
-   Hotels with similar text descriptions may receive higher similarity
    scores even if other real-world factors differ.
