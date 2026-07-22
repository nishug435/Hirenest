# Hirenest - Job Platform

A full-stack job platform built with Flask, SQLAlchemy, and modern web technologies.

## Features

- **User Authentication**: Secure registration and login with password hashing
- **Job Management**: Post, edit, and manage job listings
- **Job Applications**: Browse jobs and apply with a single click
- **User Dashboards**: Separate dashboards for employers and workers
- **Responsive Design**: Mobile-friendly user interface
- **Database Support**: SQLite database with SQLAlchemy ORM

## Project Structure

```
hirenest/
├── app/
│   ├── __init__.py          # Flask app factory
│   ├── models/              # Database models
│   │   ├── user.py          # User model
│   │   ├── job.py           # Job model
│   │   ├── application.py   # Application model
│   │   └── __init__.py
│   ├── routes/              # Flask blueprints/routes
│   │   ├── auth_routes.py   # Authentication routes
│   │   ├── job_routes.py    # Job management routes
│   │   ├── dashboard_routes.py  # Dashboard routes
│   │   ├── main_routes.py   # Main/home routes
│   │   └── __init__.py
│   ├── templates/           # HTML templates
│   │   ├── base.html        # Base template
│   │   ├── index.html       # Homepage
│   │   ├── login.html       # Login page
│   │   ├── register.html    # Registration page
│   │   ├── post_job.html    # Post job form
│   │   ├── jobs_listing.html # Browse jobs
│   │   ├── job_details.html # Job details page
│   │   ├── my_jobs.html     # My posted jobs
│   │   ├── edit_job.html    # Edit job form
│   │   ├── job_applications.html # View applications
│   │   ├── my_applications.html  # View my applications
│   │   ├── employer_dashboard.html # Employer dashboard
│   │   └── worker_dashboard.html   # Worker dashboard
│   └── static/              # Static files
│       ├── css/
│       │   └── style.css    # Main stylesheet
│       └── js/
│           └── script.js    # JavaScript utilities
├── config.py                # Flask configuration
├── run.py                   # Application entry point
├── requirements.txt         # Python dependencies
├── .env                     # Environment variables
└── database/                # Database files (created at runtime)
```

## Requirements

- Python 3.8+
- Flask 3.1.3
- Flask-SQLAlchemy 3.1.1
- Flask-Login 0.6.3
- Flask-Bcrypt 1.0.1
- python-dotenv 1.2.1

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd hirenest
```

2. Create and activate virtual environment:
```bash
python -m venv venv
.\venv\Scripts\Activate  # On Windows
source venv/bin/activate # On Linux/macOS
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Create `.env` file with configuration:
```
FLASK_ENV=development
FLASK_DEBUG=True
FLASK_PORT=5000
SECRET_KEY=your-secret-key-here
```

## Running the Application

1. Activate the virtual environment (if not already activated)
```bash
.\venv\Scripts\Activate  # On Windows
```

2. Run the application:
```bash
python run.py
```

3. Open your browser and navigate to:
```
http://localhost:5000
```

## Features Overview

### For Workers
- Browse available job listings
- Search and filter jobs by location and keywords
- View detailed job information
- Apply for jobs
- Track application status
- View dashboard with statistics

### For Employers
- Post new job listings
- Edit and delete job postings
- View applications for posted jobs
- Update application status
- View dashboard with statistics

### Database Models

**User Model**
- User ID (Primary Key)
- Name
- Email (Unique)
- Password Hash
- Role (worker/employer)
- Timestamps (created_at, updated_at)
- Active Status

**Job Model**
- Job ID (Primary Key)
- Title
- Company Name
- Location
- Description
- Salary (Optional)
- Employer ID (Foreign Key)
- Timestamps (created_at, updated_at)
- Active Status

**Application Model**
- Application ID (Primary Key)
- User ID (Foreign Key)
- Job ID (Foreign Key)
- Status (pending/accepted/rejected)
- Timestamps (applied_at, updated_at)
- Unique Constraint (user_id, job_id)

## Security Features

- Password hashing using bcrypt
- Secure session management
- CSRF protection via Flask-Login
- SQL injection prevention via SQLAlchemy
- Input validation on server-side
- Role-based access control

## API Endpoints

### Authentication
- `POST /auth/register` - User registration
- `POST /auth/login` - User login
- `GET /auth/logout` - User logout

### Jobs
- `GET /jobs/browse` - Browse all jobs
- `GET /jobs/<id>` - View job details
- `POST /jobs/<id>/apply` - Apply for a job
- `GET /jobs/post` - Post job form
- `POST /jobs/post` - Create new job
- `GET /jobs/my-jobs` - View my posted jobs
- `GET /jobs/<id>/edit` - Edit job form
- `POST /jobs/<id>/edit` - Update job
- `POST /jobs/<id>/delete` - Delete job
- `GET /jobs/<id>/applications` - View job applications

### Dashboard
- `GET /dashboard/` - Dashboard redirect
- `GET /dashboard/employer` - Employer dashboard
- `GET /dashboard/worker` - Worker dashboard
- `GET /dashboard/my-applications` - View my applications
- `POST /dashboard/update-application/<id>/<status>` - Update application status

## Future Enhancements

- AI-powered job recommendations
- Resume parsing and matching
- Admin analytics dashboard
- Email notifications
- Payment processing
- Advanced filtering and search
- User profile customization
- Messaging system

## Users Guide

### Register Account
1. Click "Register" on the homepage
2. Select your role (Worker or Employer)
3. Fill in your details and create password
4. Click "Create Account"

### Login
1. Click "Login" on the homepage
2. Enter email and password
3. Click "Login"

### For Workers - Browse and Apply
1. Click "Browse Jobs" in navigation
2. Use search and filters to find jobs
3. Click on job to view details
4. Click "Apply for This Job"
5. View applications in dashboard

### For Employers - Post Jobs
1. Click "Post Job" in navigation
2. Fill in job details
3. Click "Post Job"
4. View posted jobs in dashboard
5. Click "View Applications" to see applicants

## Testing

To test the application:

1. Register as a worker
2. Register as an employer
3. Post a job as the employer
4. Browse and apply for the job as the worker
5. Check applications in employer dashboard
6. Update application status

## Support

For issues or questions, please open an issue on the repository.

## License

This project is licensed under the MIT License.
