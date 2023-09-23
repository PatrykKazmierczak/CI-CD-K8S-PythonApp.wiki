# Django Registration and Login System

## Project Overview

The **Django Registration and Login System** is a web application developed using the acclaimed Django framework and Bootstrap for the frontend. This project's primary goal is to provide an opportunity for skill development with Django while delivering a robust registration and login system. This versatile mini-application is designed for seamless integration into larger projects requiring user authentication and management.

## Key Features

### User Registration

- **Description**: Allows new users to create a profile.
- **Functionality**: Users can register and set up their profiles.

### User Login

- **Description**: Enables registered users to access their accounts.
- **Functionality**: Users log in using their unique usernames and passwords.

### Social Authentication

- **Description**: Integrates social media login options for convenience.
- **Functionality**: Users can log in using their GitHub or Google accounts.

### User Profiles

- **Description**: Enhances user experience with personalization options.
- **Functionality**: Authenticated users can customize their profiles by adding or updating information, including avatars and bios.

### Profile Management

- **Description**: Empowers users to control their account details.
- **Functionality**: Users can modify their profile information, including username, email, password, avatar, and bio.

### "Remember Me" Feature

- **Description**: Enhances user convenience with persistent login sessions.
- **Functionality**: Users can opt to stay logged in, eliminating the need to re-enter credentials during subsequent visits.

### Password Recovery

- **Description**: Provides a straightforward way to regain access to accounts.
- **Functionality**: Users can easily recover their passwords in case of forgetfulness.

### Administrative Control

- **Description**: Enables administrators to manage user accounts.
- **Functionality**: Administrators have comprehensive control and can perform CRUD (Create, Read, Update, Delete) operations on user accounts.

## Quick Start Guide

**Setting Up Locally**

1. **Python Virtual Environment**
   - Initialize a Python virtual environment for the project.

2. **Installing Dependencies**
   - Execute the following commands to install the required dependencies:
   
     ```
     $ pip install -r requirements.txt
     ```

3. **Database Migration**
   - Perform the necessary database migration:
   
     ```
     $ python manage.py migrate
     ```

4. **Superuser Creation**
   - Create a superuser account with administrative access:
   
     ```
     $ python manage.py createsuperuser
     ```

5. **Starting the Development Server**
   - Start the development server:
   
     ```
     $ python manage.py runserver
     ```

6. **Accessing the Application**
   - Open a web browser and go to [http://localhost:8000/](http://localhost:8000/).

You are now equipped to explore and utilize the Django Registration and Login System locally on your computer. Enjoy the experience!
