# CloudComputing_pahul
CloudAttend
(Cloud-Based Student Attendance and Management System)
UCS531 | Cloud Computing Project
Thapar Institute of Engineering & Technology
________________________________________


1. Project Details
Particular	Information
Project Title	CloudAttend – Cloud-Based Student Attendance Management System
Student Name	Pahulpreet Singh Reen
Roll Number	102203007
Personal Email	preen23official@gmail.com
Thapar Email	preen_be22@thapar.edu
Contact Number	7901812887
Course Code	UCS531
Subject	Cloud Computing
Lab Faculty Advisor	Dr. Anil Singh Sir
Lab Room	L-402
Lab Day	Wednesday
Lab Timing	8:00 AM – 9:40 AM
Faculty Advisor: Dr. Anil Singh Sir



2. Abstract
CloudAttend is a cloud-based student attendance management system developed to simplify and digitize the traditional attendance recording process. The system provides a centralized platform for managing student information, recording attendance, monitoring attendance percentages and generating attendance reports.
The application provides separate interfaces for administrators/staff and students. Administrators can register students, manage departments and subjects, record attendance in bulk and monitor attendance statistics through an interactive dashboard. Students can independently access their attendance records, subject-wise percentages and attendance history.
The application is built using Python and Django, with Django REST Framework providing API functionality. Its cloud architecture incorporates Amazon Web Services (AWS), including AWS Elastic Beanstalk for application hosting, Amazon Aurora Serverless v2 for database management and AWS CloudFormation for infrastructure provisioning.
The project demonstrates how cloud computing can be integrated into a practical educational application to provide centralized data management, remote accessibility, infrastructure automation and scalable application deployment.
3. Project Objectives
1.	Develop a centralized student attendance management platform.
2.	Reduce manual attendance recording and record management.
3.	Provide separate access for administrators and students.
4.	Generate attendance statistics and subject-wise reports.
5.	Integrate cloud-based application hosting and database services.
6.	Demonstrate practical applications of AWS cloud infrastructure.



4. Proposed System Architecture
The application follows a layered architecture in which users interact with the Django web application, which processes requests and communicates with the database.


Architecture Diagram
flowchart TD
    A[Staff] --> C[Web Application]
    B[Students] --> C
    C --> D[Django 5 Backend]
    D --> E[Authentication and Business Logic]
    E --> F[Attendance Management]
    E --> G[Student Management]
    E --> H[Reports and Analytics]
    E --> I[REST API]
    D --> J[AWS Elastic Beanstalk]
    J --> K[Amazon EC2]
    K --> L[Amazon Aurora Serverless v2]
    M[AWS CloudFormation] --> J
    M --> L
    N[GitHub Actions] --> M
    L --> O[Persistent Attendance Data]

Cloud Technologies:
AWS Service	Purpose
AWS Elastic Beanstalk	Application hosting and deployment
Amazon EC2	Application computing environment
Amazon Aurora Serverless v2	Cloud database
Amazon VPC	Network isolation
AWS IAM	Access and permission management
AWS CloudFormation	Infrastructure provisioning
	
Amazon S3	Deployment package storage
Amazon CloudWatch	Monitoring and logs
GitHub Actions	Automated deployment workflow

5. Implementation Plan
The project follows these implementation stages:
Phase 1 – Application Development
•	Develop the Django-based web application.
•	Implement administrator and student authentication.
•	Create student, department and subject management modules.
•	Implement attendance recording and reporting functionality.
Phase 2 – Database Integration
•	Configure the application database.
•	Implement student and attendance data models.
•	Establish relationships between students, subjects and attendance records.
Phase 3 – Cloud Integration
•	Configure AWS cloud infrastructure.
•	Deploy the Django application using Elastic Beanstalk.
•	Integrate Amazon Aurora Serverless v2.
•	Configure infrastructure through CloudFormation.
Phase 4 – Testing and Evaluation
•	Test authentication and application functionality.
•	Verify attendance management and report generation.
•	Test database connectivity and data persistence.
•	Evaluate the application through a live demonstration.

6. Key Features
•	Role-based authentication.
•	Separate administrator and student dashboards.
•	Student registration and management.
•	Department and subject management.
•	Bulk attendance recording.
•	Present, Absent, Late and Excused attendance statuses.
•	Attendance percentage calculation.
•	Interactive attendance analytics.
•	Subject-wise attendance reports.
•	Automated student account creation.
•	Welcome email functionality.
•	REST API integration.


7. Technology Stack
Component	Technology
Programming Language	Python 3.12
Backend	Django 5.0
API Framework	Django REST Framework
Frontend	HTML, CSS, JavaScript
UI Framework	Bootstrap 5
Database – Local	SQLite
Database – Cloud	Amazon Aurora Serverless v2
Cloud Platform	Amazon Web Services
Deployment	AWS Elastic Beanstalk
Infrastructure	AWS CloudFormation
CI/CD	GitHub Actions
Data Visualization	Chart.js
Static File Serving	WhiteNoise


8. Project Structure
Cloud_Attendance_System/
│
├── Attendance_System/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── api_v1/
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   ├── serializers.py
│   ├── signals.py
│   ├── send_mail.py
│   └── migrations/
│
├── templates/
│   ├── dashboard/
│   ├── students/
│   ├── attendance/
│   ├── subjects/
│   ├── departments/
│   └── reports/
│
├── static/
│   ├── css/
│   └── js/
│
├── cloudformation/
├── .ebextensions/
├── .github/
│   └── workflows/
│
├── docs/
├── diagrams/
├── requirements.txt
├── manage.py
└── README.md



9. Local Installation
Requirements
•	Python 3.12+
•	pip
•	Git






Setup:
git clone <YOUR-REPOSITORY-URL>
cd Cloud_Attendance_System
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
Create the Student group:
python manage.py shell -c "from django.contrib.auth.models import Group; Group.objects.get_or_create(name='Student')"
Create an administrator:
python manage.py createsuperuser
Start the application:
python manage.py runserver
Access the application at:
http://127.0.0.1:8000/
For AWS deployment, refer to the deployment configuration and environment variables documented in the project.





10. Expected Outcomes
The project aims to provide a digital solution for student attendance management through centralized data storage, automated attendance calculations, interactive reporting and cloud-based application infrastructure.
It demonstrates the practical use of cloud computing concepts, including Infrastructure as Code, cloud database integration, application hosting, access management and automated deployment.
latex flowchart:- https://www.overleaf.com/project/6b28460225d180768b32467f/share#edef626c8ffb9f6cddaea9064e8b1a2f22e13afb28b306ba
