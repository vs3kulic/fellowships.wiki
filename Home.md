# Fellowships Wiki

Welcome to the **fellowships** project wiki! This project is designed for learning Python with Django. Here, you'll find all the necessary information to set up, use, and contribute to the project.

---

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Setup Instructions](#setup-instructions)
4. [Project Structure](#project-structure)
5. [Usage](#usage)
6. [Contributing](#contributing)
7. [License](#license)

---

## Overview

The **Fellowships** repository is a Django-based web application created to help users learn Python and Django development. It includes examples of templates, static files, database integration, and more.

### Technologies Used:
- **Python** (Django Framework)
- **HTML/CSS** (Frontend)
- SQLite (Database)

---

## Features

- Dynamic templates with Django.
- Static file handling (CSS, JavaScript).
- Database integration with SQLite.
- Modular project structure for scalability.

---

## Setup Instructions

Follow these steps to set up the project locally:

### Prerequisites:
1. Python 3.x installed on your system.
2. Virtual environment tools like `venv` or `virtualenv`.
3. Django installed (via `pip`).

### Steps:
1. Clone the repository:
   ```bash
   git clone https://github.com/vs3kulic/fellowships.git
   cd fellowships
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Set up the database:
   ```bash
   python manage.py migrate
   ```

5. Run the development server:
   ```bash
   python manage.py runserver
   ```

6. Open your browser and navigate to:
   ```
   http://127.0.0.1:8000/
   ```

---

## Project Structure

```
fellowships/
│
├── app/                # Main Django app with views, models, etc.
├── static/             # Static files (CSS, JS, images).
│   └── css/
│       └── styles.css  # Example CSS file.
├── templates/          # HTML templates.
├── tests/              # Test cases for the app.
├── manage.py           # Django management script.
├── requirements.txt    # Python dependencies.
└── db.sqlite3          # SQLite database file.
```

---

## Usage

### Running Locally:
Once you've set up the project, you can test its features by navigating through the web interface.

### Deployment:
For deployment on platforms like **PythonAnywhere**, follow these steps:
1. Upload your project files to PythonAnywhere.
2. Configure static files mapping in the "Web" tab:
   - URL: `/static/`
   - Directory: `/home/<your_username>/fellowships/static/`
3. Run `python manage.py collectstatic` to gather all static files.

---

## Contributing

We welcome contributions! Follow these steps to contribute:
1. Fork this repository.
2. Create a new branch for your feature or bug fix.
3. Commit your changes and push them to your forked repository.
4. Submit a pull request explaining your changes.

---

## License

This project is licensed under the MIT License.

---
