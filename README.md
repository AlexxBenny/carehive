# CareHive - Parent-Teacher-Doctor Connection Platform

A Flask-based web application that connects parents with teachers and pediatricians for their children's care and education.

## Features

- **User Authentication**: Secure login and registration system
- **School Management**: 5 schools with detailed information
- **Teacher Directory**: 25 teachers (5 per school) with subjects and contact info
- **Doctor Directory**: 10 pediatricians with ratings, specializations, and experience
- **Parent Dashboard**: View children's assigned teachers and doctors
- **Modern UI**: Beautiful, responsive design with Bootstrap 5

## Database Schema

### Tables
1. **School**: Contains school information (name, address)
2. **Teacher**: Contains teacher details (name, email, subject, school_id)
3. **Doctor**: Contains pediatrician information (name, email, specialization, rating, experience_years)
4. **Parent**: Contains parent account information (username, email, password_hash)
5. **Student**: Contains child information (name, age, parent_id, teacher_id, doctor_id)

## Setup Instructions

### Prerequisites
- Python 3.7 or higher
- PostgreSQL database (NeonDB in this case)

### Installation

1. **Clone or download the project files**

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up the database**:
   ```bash
   python populate_db.py
   ```
   This will:
   - Create all database tables
   - Populate with 5 schools
   - Add 25 teachers (5 per school)
   - Add 10 pediatricians with ratings

4. **Run the application**:
   ```bash
   python app.py
   ```

5. **Access the application**:
   Open your browser and go to `http://localhost:5000`

## Usage

### Registration
1. Click "Register" on the home page
2. Fill in parent information (username, email, password)
3. Add child information (name, age)
4. Select a teacher from the dropdown (shows teacher name, subject, and school)
5. Select a pediatrician from the dropdown (shows doctor name, specialization, rating, and experience)
6. Submit the form

### Login
1. Select your user type (Parent, Teacher, or Doctor)
2. Enter your credentials:
   - **Parents**: Use username and password
   - **Teachers**: Use email and password (default: `teacher123`)
   - **Doctors**: Use email and password (default: `doctor123`)
3. Access your appropriate dashboard

#### Sample Login Credentials:
**Parents:**
- Username: `john_smith` | Password: `parent123`
- Username: `sarah_jones` | Password: `parent123`
- Username: `mike_wilson` | Password: `parent123`

**Teachers:**
- Email: `sarah.johnson@lincoln.edu` | Password: `teacher123`
- Email: `michael.chen@lincoln.edu` | Password: `teacher123`
- Email: `robert.taylor@roosevelt.edu` | Password: `teacher123`

**Doctors:**
- Email: `sarah.williams@pediatrics.com` | Password: `doctor123`
- Email: `james.miller@pediatrics.com` | Password: `doctor123`
- Email: `maria.garcia@pediatrics.com` | Password: `doctor123`

### Dashboards

#### Parent Dashboard
- View all your registered children
- See assigned teachers with their subjects and schools
- See assigned doctors with their specializations and ratings
- Quick access to contact information

#### Teacher Dashboard
- View all students assigned to your class
- See student information and their parents
- Access to student's assigned doctors
- Quick actions for class management

#### Doctor Dashboard
- View all patients assigned to you
- See patient information and their parents
- Access to patient's assigned teachers
- Quick actions for patient care management

## Sample Data

### Schools
- Lincoln Elementary School
- Roosevelt Middle School
- Washington High School
- Jefferson Academy
- Madison Preparatory

### Teachers (5 per school)
Each school has teachers for:
- Mathematics
- Science
- English
- History
- Various other subjects (Art, PE, Music, Computer Science, Foreign Languages)

### Doctors (Pediatricians)
10 pediatricians with different specializations:
- General Pediatrics
- Pediatric Cardiology
- Pediatric Neurology
- Pediatric Oncology
- Pediatric Endocrinology
- Pediatric Surgery
- Pediatric Dermatology
- Pediatric Psychiatry
- Pediatric Immunology
- Pediatric Emergency Medicine

Each doctor has:
- Rating (4.5-4.9/5.0)
- Years of experience (10-25 years)
- Contact information

## Technology Stack

- **Backend**: Flask, SQLAlchemy
- **Database**: PostgreSQL (NeonDB)
- **Authentication**: Flask-Login
- **Frontend**: HTML5, CSS3, Bootstrap 5, Font Awesome
- **Security**: Werkzeug password hashing

## File Structure

```
carehack2/
├── app.py              # Main Flask application
├── populate_db.py      # Database population script
├── requirements.txt    # Python dependencies
├── README.md          # This file
└── templates/         # HTML templates
    ├── base.html      # Base template with navigation
    ├── index.html     # Home page
    ├── login.html     # Login page
    ├── register.html  # Registration page
    └── dashboard.html # User dashboard
```

## Security Features

- Password hashing using Werkzeug
- User session management with Flask-Login
- Form validation and error handling
- Secure database connections

## Future Enhancements

- Appointment scheduling system
- Direct messaging between parents and teachers/doctors
- File upload for medical and academic records
- Email notifications
- Mobile app development
- Advanced search and filtering
- Rating and review system

## Support

For any issues or questions, please check the code comments or create an issue in the repository. 