# internship-matching-system
Project
## Project Overview
A Python-based web application that matches students to open internships based on their skill sets. Built with Flask, tested with pytest, and deployed via Render.

## Live Demo
https://internship-matching-system.onrender.com

## Setup Instructions (Local Development)
1. Clone the repository: git clone <repo_url>
2. Navigate to the folder: cd internship-matching-system
3. Install dependencies: pip install -r requirements.txt
4. Run the app: python app.py
5. Open a browser and go to http://127.0.0.1:5000

## Automated Testing
This project uses pytest for automated testing. 
To run the tests locally, execute:
pytest
(Note: Tests also run automatically on GitHub Actions on every push/PR to main).

## Limitations
Uses a mock, database instead of a live database (e.g., PostgreSQL).
Matching algorithm is basic and relies on exact string overlaps (case-insensitive).

## Team Contributions

Nisanth134 [Admin]:

• Created GitHub repository & added team collaborators.
• Configured Branch Ruleset to protect main.
• Set up GitHub Actions workflow (pytest).
• Helped Koushik design Index.html and results.html 
• Made changes to app.py and helped Tanooj to make matcher.py
• Reviewed and merged teammates' Pull Requests and deployed website on Render

Koushik232008:

• Wrote the (tests/test_matcher.py).
• Built Flask routes and company dataset in app.py.
• Designed index.html form & results.html dashboard.
• Added work-mode sorting & skill-gap color chips.
• Verified local tests & submitted Pull Requests.

Tanooj1207:

• Configured requirements.txt (Flask, pytest,).
• Helped test the server on Render
• Created the main matcher.py backend
• Made the README.md.
• Helped Koushik to make index.html and results.html
• Helped Koushik232008 by fixing errors in app.py






