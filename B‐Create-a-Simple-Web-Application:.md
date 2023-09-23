Django Registration and Login System
This web application has been developed using the popular Django framework and Bootstrap for the frontend. The primary motivation behind creating this project was to gain hands-on experience with Django and enhance my web development skills. This mini-application is designed to be seamlessly integrated into larger projects requiring a registration and login system.

Basic Features
Registration
Users can register and create a new profile.
Login
Registered users can log in using their username and password.
Social Apps Login
Users have the option to log in using their GitHub or Google accounts.
User Profile
Once logged in, users can personalize their experience by adding or updating information, including avatars and bios, on their profile page.
Profile Update
Users can modify their profile information, including username, email, password, avatar, and bio.
Remember Me
A convenient "Remember me" feature is available, allowing users to stay logged in without having to re-enter their credentials every time they visit the site.
Forgot Password
Users can easily retrieve their password if they forget it.
Admin Panel
Administrators have full control and can perform CRUD (Create, Read, Update, Delete) operations on user accounts.
Quick Start
To set up and run this project locally on your computer, follow these steps:

Python Virtual Environment

Begin by setting up a Python virtual environment.
Install Dependencies

Run the following commands to install the required dependencies:
ruby
Copy code
$ pip install -r requirements.txt
Database Migration

Execute the migration to set up the database:
ruby
Copy code
$ python manage.py migrate
Create a Superuser

Create a superuser account for administrative access:
ruby
Copy code
$ python manage.py createsuperuser
Run the Server

Start the development server:
ruby
Copy code
$ python manage.py runserver
Access the Application

Open a web browser and navigate to http://localhost:8000/.
You're now ready to explore and use the Django Registration and Login System locally on your computer. Enjoy!