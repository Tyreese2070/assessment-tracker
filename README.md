# Assessment Tracker

A Flask web app for keeping track of university assessments: what is due, when, and what is already done. Made for the COMP2011 Web Application Development coursework at the University of Leeds.

![All assessments page](images/home.png)

## Features

- Add an assessment with a module code, title, description and due date
- Edit or remove assessments
- Mark them complete, or move them back to incomplete
- See everything together, or only current or completed assessments

![New assessment form](images/new-assessment.png)

## Built with

Flask, Flask-SQLAlchemy with SQLite, Flask-WTF, Flask-Migrate, Jinja templates and Bootstrap.

## Run it

Last tested with Python 3.12. The `venv` folder in the repo is a Linux environment, so make your own:

```bash
git clone https://github.com/Tyreese2070/assessment-tracker.git
cd assessment-tracker/COMP2011-web-dev-main/coursework1
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt Flask-WTF Flask-Migrate
python run.py
```

Then open http://127.0.0.1:5000. Flask-WTF and Flask-Migrate are listed separately because they are missing from `requirements.txt`.

The repo includes a sample `app.db`. To start empty, delete it and run `python db_create.py`.

## Pages

| Path | Page |
|---|---|
| `/` | All assessments |
| `/newAssessment` | Add an assessment |
| `/currentAssessments` | Assessments still to do |
| `/completedAssessments` | Finished assessments |
| `/edit/<id>` | Edit an assessment |

## Structure

```text
COMP2011-web-dev-main/coursework1/
├── run.py            Starts the app
├── config.py         Database and security settings
├── db_create.py      Creates the database table
├── app/
│   ├── views.py      Pages and button actions
│   ├── models.py     Assessment table
│   ├── forms.py      Add and edit form
│   ├── static/       CSS
│   └── templates/    HTML pages
└── migrations/       Database migrations
```

## Licence

All rights reserved. The code is public to view, not open source. See [LICENSE](LICENSE).
