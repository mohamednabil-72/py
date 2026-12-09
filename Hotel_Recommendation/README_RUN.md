# How to Run the Hotel Recommendation System

This guide explains how to run the project locally in Visual Studio Code
using a Jupyter Notebook.

## 1. Requirements

Install the following:

-   Python
-   Visual Studio Code
-   The **Python** extension for VS Code
-   The **Jupyter** extension for VS Code

## 2. Open the Project

1.  Open the project folder in Visual Studio Code.
2.  Open the hotel recommendation `.ipynb` notebook.
3.  Select a Python kernel from the notebook's kernel selector.

## 3. Install the Required Packages

Open the VS Code terminal and run:

``` bash
python -m pip install pandas datasets scikit-learn
```

If `python` is not recognized on Windows, try:

``` bash
py -m pip install pandas datasets scikit-learn
```

## 4. Run the Notebook

Run the notebook cells **from top to bottom**, in order.

The notebook performs these operations:

1.  Imports the required libraries.
2.  Downloads and loads the three dataset configurations from Hugging
    Face.
3.  Saves the original tables as `hotels.csv`, `hotel_details.csv`, and
    `hotel_amenities.csv` in the notebook's current working directory.
4.  Merges the hotel data and amenities.
5.  Explores and cleans the data.
6.  Selects the features and creates the `tags` text column.
7.  Converts tags into vectors with `CountVectorizer`.
8.  Calculates the cosine similarity matrix.
9.  Defines the `recommend_hotel()` function.
10. Displays available hotel names and tests the recommendation system.

**Important:** The first dataset-loading run requires an internet
connection. The dataset is downloaded and cached by Hugging Face
Datasets.

## 5. Test the Recommendation System

The final test section contains two cells.

First, display sample hotels:

``` python
new_df[["name", "city"]].head(20)
```

Then request recommendations for the first hotel in the dataset:

``` python
recommend_hotel(new_df.iloc[0]["name"])
```

To test another hotel, copy an exact hotel name from the displayed list
and pass it as a string:

``` python
recommend_hotel("Hotel Name")
```

Replace `Hotel Name` with an actual name from the dataset.

The function prints up to five similar hotels, their cities, and their
cosine similarity scores.

## 6. Troubleshooting

-   **Package not found:** install the packages using the selected
    notebook kernel's Python interpreter.
-   **Kernel or import issue:** verify that the selected kernel is the
    environment where the packages were installed.
-   **Dataset download error:** check the internet connection and try
    running the dataset-loading cell again.
-   **Hotel not found:** use the exact hotel name shown in
    `new_df[["name", "city"]].head(20)`.

## Dataset Source

https://huggingface.co/datasets/happyendpoint/hotels-in-60-major-cities
