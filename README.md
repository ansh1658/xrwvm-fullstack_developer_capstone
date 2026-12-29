# Car Dealership Review Application

## IBM Full Stack Developer Capstone Project

This project is part of the IBM Full Stack Developer Professional Certificate.

The objective of this project is to develop a full-stack web application for a national car dealership network across the United States. The application is designed to help customers discover dealerships, filter dealerships by state, read customer reviews, and submit their own reviews after authentication.

The application follows a microservices-based architecture using Django, React, Node.js, Express.js, MongoDB, and IBM Cloud services.

## Project Objectives

- Develop a responsive car dealership review website.
- Implement user registration, login, and logout functionality.
- Display dealerships and filter them by state.
- Allow authenticated users to submit dealership reviews.
- Manage car manufacturers and models using Django Admin.
- Perform sentiment analysis on customer reviews.
- Containerize backend services using Docker.
- Implement continuous integration using GitHub Actions.
- Deploy the application using Kubernetes.

## Technologies Used

| Technology | Purpose |
|------------|---------|
| HTML5 | Web page structure |
| CSS3 | Styling and layout |
| Bootstrap | Responsive user interface |
| JavaScript | Client-side functionality |
| React.js | Interactive frontend components |
| Python | Backend development |
| Django | Web framework and user authentication |
| SQLite | User, car make, and car model data |
| Node.js | Backend microservices |
| Express.js | REST API development |
| MongoDB | Dealership and review storage |
| Docker | Application containerization |
| Kubernetes | Application deployment |
| IBM Cloud Code Engine | Sentiment analysis service |
| GitHub Actions | Continuous integration |
| Git and GitHub | Version control |

## Application Features

### Anonymous Users

- View the homepage.
- Access the About Us and Contact Us pages.
- Browse available dealerships.
- Filter dealerships by state.
- View dealership details and customer reviews.
- Register for a new account.
- Log in using registered credentials.

### Authenticated Users

- Access all public features.
- Submit dealership reviews.
- Provide vehicle purchase information.
- Select car makes, models, and manufacturing years.
- Log out of the application.

### Administrator

- Access the Django administration panel.
- Manage registered users.
- Add and manage car manufacturers.
- Add and manage car models.

## Application Architecture

The project consists of three primary application services.

### 1. Django Web Application

The Django application manages user authentication, application routing, frontend integration, car information, and communication with external microservices.

SQLite is used to store user information, car makes, and car models.

### 2. Dealerships and Reviews Service

The Node.js and Express.js microservice manages dealership information and customer reviews using MongoDB.

The service is designed to run inside Docker containers.

### 3. Sentiment Analyzer Service

The sentiment analysis service is designed to classify customer reviews into three categories.

- Positive
- Negative
- Neutral

The service is intended to be deployed using IBM Cloud Code Engine.

## Project Structure

```text
xrwvm-fullstack_developer_capstone/
├── server/
│   ├── database/
│   ├── djangoapp/
│   │   ├── microservices/
│   │   ├── admin.py
│   │   ├── models.py
│   │   ├── populate.py
│   │   ├── restapis.py
│   │   ├── urls.py
│   │   └── views.py
│   ├── djangoproj/
│   │   ├── settings.py
│   │   ├── urls.py
│   │   ├── asgi.py
│   │   └── wsgi.py
│   ├── frontend/
│   │   ├── public/
│   │   ├── src/
│   │   ├── static/
│   │   └── package.json
│   ├── manage.py
│   ├── package.json
│   └── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/ansh1658/xrwvm-fullstack_developer_capstone.git
cd xrwvm-fullstack_developer_capstone/server
```

### 2. Create a Python virtual environment

```bash
python3 -m pip install virtualenv
python3 -m virtualenv djangoenv
source djangoenv/bin/activate
```

### 3. Install Python dependencies

```bash
python3 -m pip install -r requirements.txt
```

### 4. Apply database migrations

```bash
python3 manage.py makemigrations
python3 manage.py migrate
```

### 5. Create a Django superuser

```bash
python3 manage.py createsuperuser
```

### 6. Install and build the React frontend

```bash
cd frontend
npm install
npm run build
cd ..
```

### 7. Start the Django development server

```bash
python3 manage.py runserver
```

Open the application at:

http://127.0.0.1:8000/

The Django administration panel is available at:

http://127.0.0.1:8000/admin/

Additional backend services are required for dealership data, reviews, and sentiment analysis.

## Project Milestones

- [x] GitHub repository setup
- [x] Python development environment setup
- [x] Database migrations
- [ ] Static pages
- [ ] User management
- [ ] Backend microservices
- [ ] Sentiment analysis
- [ ] Dynamic pages
- [ ] Continuous integration
- [ ] Containerization
- [ ] Kubernetes deployment
- [ ] Final application testing

## Development Environment

IBM Skills Network Cloud IDE

## Course

IBM Full Stack Developer Professional Certificate

Full Stack Application Development Capstone Project

## License

This project is distributed under the Apache License 2.0.