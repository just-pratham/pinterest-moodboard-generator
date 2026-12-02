Pinterest Moodboard Generator

A Pinterest-inspired web application built using Python and Django that allows users to create, organize and personalize moodboards by collecting images that represent their ideas, interests and inspiration.

The application integrates the Unsplash API to provide image recommendations based on moodboard titles, descriptions and existing image captions, making it easier to discover relevant visual inspiration.

Project Overview

The Pinterest Moodboard Generator aims to provide a simple and visually appealing platform for organizing creative ideas.

Users can create moodboards, add images through URLs or discover relevant images using Unsplash recommendations. Images are displayed in a responsive Pinterest-style masonry layout.

Features

1. Moodboard Management

- Create moodboards with custom titles and descriptions.
- View all created moodboards.
- Open individual moodboards.
- Customize moodboard background colors.

2. Image Management

- Add images to moodboards using image URLs.
- Add captions to images.
- Edit existing image details.
- Delete images from moodboards.
- Display images in a Pinterest-style masonry layout.
- Responsive image gallery with hover interactions.
- Fallback interface for unavailable images.

3. Unsplash API Integration

- Integrated Unsplash API for image discovery.
- Generate image recommendations using moodboard information.
- Recommendations consider moodboard titles, descriptions and existing image captions.
- Refresh recommendations to discover more images.
- Add recommended images directly to moodboards.
- Prevent duplicate recommended images from appearing in the same moodboard.

4. User Interface

- Clean and minimal interface inspired by Pinterest.
- Responsive navigation and layouts.
- Interactive image cards.
- Image hover effects and captions.
- Success notifications with automatic dismissal.
- Responsive design for different screen sizes.

Technology Stack

Category| Technologies
Programming Language| Python
Backend Framework| Django
Frontend| HTML5, CSS3, JavaScript
Database| SQLite
API Integration| Unsplash API
HTTP Requests| Python Requests
Environment Variables| Python-dotenv
Version Control| Git and GitHub
Development Tools| VS Code

Project Structure

Pinterest-Moodboard-Generator/
│
├── boards/
│   ├── migrations/
│   ├── templates/
│   │   └── boards/
│   ├── static/
│   │   └── css/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── services.py
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── .env
├── .gitignore
├── db.sqlite3
├── manage.py
└── README.md

Installation and Setup

Follow these steps to run the project locally.

1. Clone the Repository

git clone https://github.com/just-pratham/pinterest-moodboard-generator.git

2. Navigate to the Project Directory

cd pinterest-moodboard-generator

3. Create a Virtual Environment

python -m venv venv

4. Activate the Virtual Environment

Windows PowerShell:

.\venv\Scripts\Activate.ps1

5. Install Dependencies

python -m pip install django requests python-dotenv

6. Configure Environment Variables

Create a ".env" file in the project's root directory.

Add your Unsplash Access Key:

UNSPLASH_ACCESS_KEY=your_unsplash_access_key

Obtain an API key by creating an application through the "Unsplash Developer Portal" (https://unsplash.com/developers).

Never upload your actual API keys or other secrets to GitHub.

7. Apply Database Migrations

python manage.py migrate

8. Start the Development Server

python manage.py runserver

Open the following URL in your browser:

http://127.0.0.1:8000/

Future Enhancements

The project is actively being developed. Planned improvements include:

- User registration and login.
- Individual user profiles.
- Personal moodboard collections.
- Edit and delete complete moodboards.
- Explore page for discovering moodboards.
- Improved image recommendation algorithms.
- Additional UI/UX refinements.
- Free cloud deployment.

Learning Outcomes

Through this project, I have gained practical experience in:

- Developing web applications using Python and Django.
- Understanding the Model-View-Template (MVT) architecture.
- Designing database models and managing relationships using Django ORM.
- Implementing CRUD operations.
- Integrating third-party REST APIs.
- Managing environment variables and API credentials.
- Building responsive frontend interfaces.
- Debugging and resolving backend and frontend issues.
- Using Git and GitHub for version control and project management.

Author

Prathamesh

GitHub: "just-pratham" (https://github.com/just-pratham)

---

This project was developed as a hands-on learning project to strengthen Python Full Stack Development skills.
