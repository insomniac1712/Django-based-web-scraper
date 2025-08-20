# Django Link Scraper

This project is a Django web application that scrapes all links from a given website and displays them in a table. You can also clear all saved links from the database.

## Features
- Enter a website URL to scrape all anchor links (`<a>` tags)
- View scraped links (name and address) in a table
- Delete all saved links with one click

## Setup
1. Clone the repository
2. Create and activate a virtual environment:
   ```sh
   python -m venv env
   env\Scripts\activate  # On Windows
   ```
3. Install dependencies:
   ```sh
   pip install -r requirements.txt
   ```
4. Run migrations:
   ```sh
   python manage.py migrate
   ```
5. Start the development server:
   ```sh
   python manage.py runserver
   ```
6. Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

## Usage
- Enter a site URL and click "Scrape" to collect links.
- Click "Delete" to remove all links from the database.

## Project Structure
- `mysite/` - Django project folder
- `myapp/` - Main app with views, models, templates
- `env/` - Virtual environment (not tracked by git)

## Requirements
- Python 3.8+
- Django 5.x
- requests
- beautifulsoup4

