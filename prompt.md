## 1. Planning Features & System Architecture

### Structured Prompt Used
> **Context:** We are building a 3-person Python and Flask web application (`InternMatch`) that matches students with internships based on technical skills and work-mode preferences.  
> **Task:** Propose a modular project structure and feature plan separating the matching algorithm, web routes, frontend templates, and automated tests.  
> **Constraints:** Keep the core matching logic independent of Flask so `pytest` can test it directly. Support a 12-company dataset with metadata (`location`, `work_mode`, `duration`, `stipend`) and avoid single-page reload scrolling issues.  
> **Output Format:** File-by-file architecture plan and routing flow.

### How We Used & Verified the Output
* **Architecture Adopted:** Split the application into `matcher.py` (pure Python set-intersection scoring), `app.py` (Flask routes and 12-company dataset), `templates/index.html` (application form), `templates/results.html` (dedicated dashboard subpage), and `tests/test_matcher.py` (`pytest` suite).
* **Manual Adjustments & Verification:**
  * Refined the routing flow from a single `/` reload into two routes (`GET /` and `POST /results`) so submitting the form opens the results page directly at the top of the screen.
  * Added a secondary tie-breaking sort in `app.py` so internships matching the student's preferred `work_mode` (`Remote`, `Hybrid`, or `On-site`) rank higher when skill percentages are equal.
  * Verified the complete user flow locally on `http://127.0.0.1:5000` across desktop and mobile screen widths.

---

## 2. Explaining & Debugging Errors

### Structured Prompt Used
> **Context:** In `app.py`, we call `get_best_matches(student, INTERNSHIPS)` from `matcher.py`. During testing, passing raw form strings or missing keys caused `TypeError` and `KeyError` crashes, and visiting `/results` directly via browser URL threw a `405 Method Not Allowed` error.  
> **Task:** Explain the root causes of these three issues and show clean defensive fixes in `matcher.py` and `app.py`.  
> **Constraints:** Keep error messages explicit for unit testing (`TypeError`, `ValueError`, `KeyError`) and redirect direct `GET /results` visits back to the home form.  
> **Output Format:** Root-cause explanation followed by corrected Python snippets.

### How We Used & Verified the Output
* **Root Causes Identified:**
  1. `calculate_match_score()` expected `list` inputs, whereas raw HTML form inputs arrived as comma-separated strings.
  2. `get_best_matches()` required a `student` dictionary containing a `'skills'` key.
  3. `/results` originally accepted only `POST` requests, causing direct browser visits (`GET`) to fail.
* **Manual Adjustments & Verification:**
  * Parsed comma-separated skills in `app.py` (`[s.strip() for s in raw_skills.split(",") if s.strip()]`) before passing the `student` dictionary to `matcher.py`.
  * Added explicit `isinstance()` and `'skills' not in student` checks in `matcher.py`, plus `if request.method == "GET": return redirect(url_for("index"))` in `app.py`.
  * Verified both error cases using `pytest.raises(TypeError)` and `pytest.raises(KeyError)` in `tests/test_matcher.py` and tested direct `/results` navigation in the browser.

---

## 3. Generating Automated Test Ideas (`pytest`)

### Structured Prompt Used
> **Context:** Here is our `matcher.py` implementation containing `calculate_match_score(student_skills, internship_skills)` and `get_best_matches(student, internships_db)`.  
> **Task:** Generate a comprehensive list of `pytest` unit test cases covering normal behavior, boundary conditions, and invalid inputs.  
> **Constraints:** Do not depend on Flask or external databases. Every test function must be deterministic and fast.  
> **Output Format:** Structured list of test scenarios with expected return values or exceptions.

### How We Used & Verified the Output
* **Test Scenarios Implemented in `tests/test_matcher.py`:**
  1. **Exact Match (`100.0`):** Student holds all required skills for an internship.
  2. **Partial Match (`50.0`):** Student matches half of the required skills.
  3. **Zero Overlap & Empty Student Skills (`0.0`):** Student has unrelated skills or an empty list `[]`.
  4. **Empty Internship Requirements (`100.0`):** Internship lists no prerequisite skills `[]`.
  5. **Whitespace & Case Normalization:** Inputs like `["  PYTHON ", "Flask"]` match `["python", "flask"]`.
  6. **Descending Sort & Non-Mutation:** `get_best_matches()` ranks highest scores first without modifying the original `INTERNSHIPS` list.
  7. **Invalid Input Exceptions:** Non-list inputs raise `TypeError`; missing `'skills'` key raises `KeyError`.
* **Manual Adjustments & Verification:**
  * Executed `pytest -v` locally in the terminal and configured `.github/workflows/pytest.yml` so GitHub Actions automatically runs the full suite on every push and Pull Request.

---

## 4. Code Review & Quality Optimization

### Structured Prompt Used
> **Context:** Review `matcher.py`, `app.py`, `requirements.txt`, and `.gitignore` before we merge our feature branches into `main` and deploy to Render.  
> **Task:** Identify potential bugs, state-mutation risks, missing production dependencies, or repository clutter issues.  
> **Constraints:** Keep the codebase beginner-friendly, readable, and aligned with standard Python and Flask deployment practices.  
> **Output Format:** Actionable code review checklist with specific fixes.

### How We Used & Verified the Output
* **Improvements Applied from Code Review:**
  * **Prevented Dictionary Mutation:** Confirmed `match_result = internship.copy()` is used inside `get_best_matches()` so adding `'match_score'` never mutates the master `INTERNSHIPS` dataset across user requests.
  * **Production Server Readiness:** Added `gunicorn` alongside `Flask` and `pytest` in `requirements.txt` so Render runs `gunicorn app:app` reliably instead of Flask's development server.
  * **Repository Hygiene (`.gitignore`):** Added rules to exclude `venv/`, `__pycache__/`, `.pytest_cache/`, `.vscode/`, `.vs/`, and `.env` so only clean source files are tracked in Git.

---

## 5. Summary Verification Matrix

| Area | AI Assistance Used | How Our Team Verified the Output | Status |
| :--- | :--- | :--- | :--- |
| **Feature & Route Design** | Planned 3-tier structure, 12-company metadata schema, and `/` → `/results` flow. | Manually tested form submissions, work-mode tie-breaking, and UI layout in browser. | Verified |
| **Error & Edge-Case Handling** | Diagnosed `TypeError`, `KeyError`, and `GET /results` redirect behavior. | Tested invalid inputs in Python shell and verified browser redirect behavior. | Verified |
| **Unit Testing (`pytest`)** | Generated edge-case test ideas for `tests/test_matcher.py`. | Ran `pytest` locally and verified green CI checks in GitHub Actions on Pull Requests. | Verified |
| **Code Review & Deployment** | Reviewed `internship.copy()`, `.gitignore` rules, and `gunicorn` setup. | Reviewed Pull Request diffs with teammates and verified live site on Render. | Verified |
