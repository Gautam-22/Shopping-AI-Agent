# AI Shopping Assistant

## Overview

AI Shopping Assistant is a Streamlit application that helps users
discover and order products from a local SQLite store using natural
language or an uploaded product image. The application uses a LangChain
agent powered by Groq LLMs to search products, retrieve ratings, analyze
images, and place orders.

## Features

-   Natural language product search
-   Image-based product search
-   Product filtering by price and organic status
-   Customer ratings and review summaries
-   Order placement with confirmation
-   SQLite-backed product, review, and order storage

## Project Structure

    app.py               # Streamlit user interface
    shopping_agent.py    # LangChain agent and tools
    reviews_api.py       # Product rating API
    setup_db.py          # Creates and populates the SQLite database
    store.db             # SQLite database (generated)

## Prerequisites

-   Python 3.10+
-   Groq API Key

## Installation

1.  Clone the repository.

2.  Create and activate a virtual environment.

3.  Install dependencies:

        pip install -r requirements.txt

4.  Create a `.env` file:

        GROQ_API_KEY=your_groq_api_key

5.  Initialize the database:

        python setup_db.py

## Running the Application

Start the Streamlit application:

    streamlit run app.py

The application will open in your browser.

## Usage

### Text Search

Example: - I want organic honey under \$15 with 4+ rating - Show me
olive oil below \$20 - Find organic coffee

The assistant searches the database, retrieves ratings, and recommends
matching products.

### Image Search

1.  Upload a product image from the sidebar.
2.  Click **Find similar products**.
3.  The assistant analyzes the image and recommends similar products.

### Ordering

After recommendations are displayed, confirm your purchase by replying
with: - Yes - Order number 2 - Get me the first one

The order is stored in the database and a confirmation is returned.

## Database

The project creates three tables: - products - reviews - orders

`setup_db.py` populates the database with sample products and reviews.

## Technologies Used

-   Streamlit
-   LangChain
-   Groq LLM
-   SQLite
-   Python

## Notes

-   Run `setup_db.py` whenever you need to recreate the sample database.
-   Ensure the Groq API key is available before starting the
    application.
