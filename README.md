# Quick Note Application

## About the Project
Quick Note Application is a simple web application developed using Python and Flask. It allows users to write and save notes. All notes are stored in an SQLite database.

## Technologies Used
- Python
- Flask
- HTML
- CSS
- JavaScript
- SQLite

## Features
- Add and save notes.
- View all saved notes.
- Display newest notes first.
- Prevent empty notes.
- Store notes permanently in SQLite.
- Display notes without refreshing the page.

## Project Structure

```text
Quick-Note-App/
│
├── app.py
├── notes.db
├── requirements.txt
├── README.md
│
└── templates/
    └── index.html
```

## Setup Instructions

1. Install Python on your computer.
2. Download or clone this repository.
3. Open the project folder in VS Code.
4. Open the terminal.
5. Install the required package:

```bash
pip install -r requirements.txt
```

## How to Run

Run the following command:

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

You can now write and save your notes.

## Database

SQLite is used to store notes. The database contains a notes table with three columns:

- id
- text
- created_at

## Screenshot

See the application screenshot in `screenshot.png`.
## Screenshot

![Quick Note Application](screenshot.png)