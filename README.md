# InternAI / PM Internship

InternAI is a Flask-based internship portal with role-based access for students, organizations, and admins. It combines internship management with AI-powered features such as matching, recommendations, skill-gap analysis, interview practice, certificate verification, and candidate allocation.

## Main Features

- Role-based login and dashboards for students, organizations, and admins.
- Student registration, profile management, portfolio uploads, certificates, and internship experience tracking.
- Internship browsing, applying, and withdrawal for students.
- Organization verification workflow before posting internships.
- Internship creation, application review, shortlisting, and matched candidate views for organizations.
- Admin approval for internships, organization verification, student management, reporting, notifications, activity logs, and settings.
- AI internship matching based on skills and profile data.
- AI career path recommendations.
- AI skill-gap detection for internships.
- AI success probability scoring.
- AI recommendation engine for internships.
- AI personality quiz and culture matching.
- AI interview question generation and answer evaluation.
- AI scoreboard / gamified student scoring.
- Resume extraction and AI resume analysis.
- Certificate verification tools for students and organizations.
- Automated allocation support for admins.
- Email-based notifications for OTP and internship status updates when SMTP credentials are configured.

## Login Credentials

The app supports password-based login. The default accounts are split by role:

### Admin

- Email: `admin@gmail.com`
- Password: `admin123`

### Demo Students

- Email pattern: `student1_<name>@student.com`, `student2_<name>@student.com`, and so on up to the seeded student set.
- Password: `student123`

### Demo Organizations

- Email pattern: demo organization accounts such as `hr@technova.io`, `careers@datamind.ai`, `jobs@cloudedge.com`, `studio@designhub.in`, `recruit@securenet.co`, and `team@innostartup.in`.
- Password: `org123`

### Verified Partner Organizations

- Many preloaded partner organization accounts are seeded with the password `admin123`.
- These include the large verified company accounts created by `seed.py`.

## Setup

1. Create and activate a virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Initialize the database if needed:

```bash
python init_db.py
```

4. Seed demo data:

```bash
python seed.py
```

5. Start the app:

```bash
python app.py
```

## Optional Email Configuration

Set these environment variables if you want OTP and notification emails to be sent through Gmail SMTP:

- `MAIL_USERNAME`
- `MAIL_PASSWORD`

If they are not set, the app falls back to printing OTPs in the console during development.

## Project Structure

- `app.py` - Flask application, routes, models, authentication, and role logic.
- `ai/matcher.py` - AI and matching utilities.
- `seed.py` - Demo data for organizations, internships, and students.
- `init_db.py` - Database initialization.
- `templates/` - Jinja2 HTML templates for all pages.
- `static/` - CSS and uploaded files.

## User Flows

### Student

- Register or log in.
- Update profile details and skills.
- Upload resume, certificates, and internship experience.
- Browse approved internships.
- Apply for internships and view recommendations.
- Use the AI hub for career paths, skill-gap analysis, interview practice, and certificate verification.

### Organization

- Register or log in.
- Complete verification if the account is not yet submitted.
- Create internships and manage postings.
- Review applications, shortlist candidates, and inspect matched candidates.
- Verify certificates and track internship performance.

### Admin

- Log in with the admin account.
- Review and approve internships.
- Verify organizations.
- View student and organization records.
- Track reports, notifications, activity logs, and platform settings.
- Run AI allocation tools.

## Notes

- The app uses SQLite by default with a local database file.
- Hardcoded demo credentials are present in the seed data for development and testing.
- Uploaded files are stored under `instance/static/uploads/`.
