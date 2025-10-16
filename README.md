# 🎬 Netflix Clone API

A robust RESTful API for a Netflix-like streaming platform built with Django REST Framework. This API provides comprehensive movie management, user authentication, watch history tracking, and advanced features like password reset and user statistics.

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Django](https://img.shields.io/badge/Django-5.2.4-green.svg)](https://www.djangoproject.com/)
[![DRF](https://img.shields.io/badge/DRF-3.16.0-red.svg)](https://www.django-rest-framework.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [API Documentation](#api-documentation)
- [Authentication](#authentication)
- [Usage Examples](#usage-examples)
- [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### Core Features
- 🎥 **Content Management**: Full CRUD operations for movies/series with genre classification
- 👤 **User Management**: Complete user registration, profile management, and authentication
- 📊 **Watch History**: Track user viewing history with soft delete capability
- 🔍 **Advanced Search**: Filter content by genre, director, title, and description
- 📈 **Statistics**: Comprehensive analytics for users and content

### Advanced Features
- 🔐 **Multiple Authentication**: Token-based (DRF Token) and JWT authentication
- 📧 **Password Reset**: Email-based password recovery with verification codes
- 🚦 **Rate Limiting**: Built-in throttling for API protection
- 🔒 **Permissions System**: Granular permissions (IsOwner, IsSuperUser, IsAuthenticated, etc.)
- 📱 **CORS Support**: Cross-origin resource sharing for web/mobile clients
- 📝 **API Documentation**: Auto-generated Swagger/ReDoc documentation
- ⚡ **Caching**: Response caching for improved performance
- 🎯 **Time-based Permissions**: Custom permission for time-restricted access

## 🛠 Tech Stack

### Backend Framework
- **Django 5.2.4** - High-level Python web framework
- **Django REST Framework 3.16.0** - Powerful toolkit for building Web APIs
- **Python 3.8+** - Programming language

### Database
- **MySQL** - Primary database (configurable)
- **SQLite** - Development/testing alternative

### Authentication & Security
- **djangorestframework-simplejwt 5.5.1** - JWT authentication
- **django-cors-headers 4.7.0** - CORS handling
- **Token Authentication** - DRF built-in token auth

### Documentation
- **drf-yasg 1.21.10** - Swagger/OpenAPI documentation generator

### Additional Libraries
- **Pillow 11.3.0** - Image processing for profile pictures
- **python-dotenv 1.1.1** - Environment variable management
- **django-filter 25.1** - Advanced filtering capabilities
- **httpie 3.2.4** - HTTP client for testing

## 📁 Project Structure

```
drf_netflix/
├── movie/                      # Main application
│   ├── models/
│   │   ├── account.py         # User Profile model
│   │   └── movie.py           # Content, Genre, WatchHistory models
│   ├── serializers/
│   │   ├── account.py         # User/Profile serializers
│   │   └── movie.py           # Content/Genre serializers
│   ├── views/
│   │   ├── account.py         # User management views
│   │   └── movie.py           # Content management views
│   ├── permissions.py         # Custom permission classes
│   ├── validators.py          # Custom validators
│   └── urls.py               # API endpoints
├── root/                      # Project settings
│   ├── settings.py           # Configuration
│   ├── urls.py               # Root URL configuration
│   └── wsgi.py               # WSGI configuration
├── requirements.txt          # Python dependencies
├── manage.py                # Django management script
├── Makefile                 # Shortcuts for common commands
└── README.md               # Project documentation
```

## 🚀 Installation

### Prerequisites
- Python 3.8 or higher
- MySQL (or use SQLite for development)
- pip (Python package manager)
- Virtual environment tool (venv, virtualenv, or conda)

### Step-by-Step Installation

1. **Clone the repository**
```bash
git clone https://github.com/SolijonovAsadbek/drf_netflix.git
cd drf_netflix
```

2. **Create and activate virtual environment**
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/Mac
python3 -m venv venv
source venv/bin/activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Create `.env` file**
```bash
# Copy the example below and create .env in project root
```

5. **Run migrations**
```bash
# Using Makefile
make mig

# Or manually
python manage.py makemigrations
python manage.py migrate
```

6. **Create superuser**
```bash
python manage.py createsuperuser
```

7. **Run development server**
```bash
python manage.py runserver
```

The API will be available at `http://localhost:8000/`

## ⚙️ Configuration

Create a `.env` file in the project root with the following variables:

```env
# Django Settings
SECRET_KEY=your-secret-key-here
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

# Database Configuration (MySQL)
MYSQL_ENGINE=django.db.backends.mysql
MYSQL_DB=netflix_db
MYSQL_USER=root
MYSQL_PASSWORD=your_password
MYSQL_HOST=localhost

# Email Configuration (for password reset)
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password

# CORS Settings
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://localhost:8080
CSRF_TRUSTED_ORIGINS=http://localhost:3000,http://localhost:8080
```

### Database Configuration

**For MySQL:**
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'netflix_db',
        'USER': 'root',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
    }
}
```

**For SQLite (Development):**
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}
```

## 📚 API Documentation

Once the server is running, access interactive API documentation:

- **Swagger UI**: http://localhost:8000/swagger/
- **ReDoc**: http://localhost:8000/redoc/

### Main Endpoints

#### Authentication
```
POST   /register/              - Register new user
POST   /login/                 - Login and get token
POST   /logout/                - Logout user
POST   /api/token/             - Get JWT token
POST   /api/token/refresh/     - Refresh JWT token
POST   /reset-password/        - Request password reset
POST   /reset-password-confirm/ - Confirm password reset
```

#### Users
```
GET    /users/                 - List all users
POST   /users/                 - Create user
GET    /users/<id>/            - Get user details
PATCH  /users/<id>/            - Update user
DELETE /users/<id>/            - Delete user
GET    /user-statistics/       - Get user statistics
```

#### Genres
```
GET    /                       - List all genres
POST   /                       - Create genre
GET    /<id>/                  - Get genre details
PUT    /<id>/                  - Update genre
DELETE /<id>/                  - Delete genre
```

#### Content (Movies/Series)
```
GET    /contents/              - List all content
POST   /contents/              - Create content
GET    /contents/<id>/         - Get content details
PUT    /contents/<id>/         - Update content
PATCH  /contents/<id>/         - Partial update
DELETE /contents/<id>/         - Delete content
```

#### Watch History
```
GET    /history/               - List watch history
POST   /history/               - Add to history
DELETE /history/<id>/delete/   - Remove from history (soft delete)
```

## 🔐 Authentication

The API supports three authentication methods:

### 1. Token Authentication (DRF Token)
```bash
# Get token
curl -X POST http://localhost:8000/login/ \
  -H "Content-Type: application/json" \
  -d '{"username": "user", "password": "pass"}'

# Use token
curl http://localhost:8000/contents/ \
  -H "Authorization: Token your-token-here"
```

### 2. JWT Authentication
```bash
# Get JWT token
curl -X POST http://localhost:8000/api/token/ \
  -H "Content-Type: application/json" \
  -d '{"username": "user", "password": "pass"}'

# Use JWT token
curl http://localhost:8000/contents/ \
  -H "Authorization: Bearer your-jwt-token-here"
```

### 3. Session Authentication
Used for browsable API interface.

## 💡 Usage Examples

### Register New User
```bash
curl -X POST http://localhost:8000/register/ \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john_doe",
    "email": "john@example.com",
    "password": "secure_pass123",
    "password_confirm": "secure_pass123",
    "phone": "+998901234567",
    "first_name": "John",
    "last_name": "Doe"
  }'
```

### Create Content
```bash
curl -X POST http://localhost:8000/contents/ \
  -H "Authorization: Token your-token" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Inception",
    "director": "Christopher Nolan",
    "description": "A thief who steals corporate secrets...",
    "genres": [1, 2],
    "duration": 8880,
    "release_date": "2010-07-16",
    "thumbnail_url": "https://example.com/inception.jpg",
    "video_url": "https://example.com/inception.mp4"
  }'
```

### Search Content
```bash
# Search by genre
curl "http://localhost:8000/contents/?genre=action"

# Search by director
curl "http://localhost:8000/contents/?director=nolan"

# Combined search
curl "http://localhost:8000/contents/?genre=thriller&director=nolan"
```

### Add to Watch History
```bash
curl -X POST http://localhost:8000/history/ \
  -H "Authorization: Token your-token" \
  -H "Content-Type: application/json" \
  -d '{
    "user": 1,
    "content": 5
  }'
```

## 🧪 Testing

### Run Tests
```bash
python manage.py test
```

### Test with HTTPie
```bash
# Install httpie
pip install httpie

# Test endpoints
http GET http://localhost:8000/contents/
http POST http://localhost:8000/login/ username=admin password=admin
```

### Manual Testing Checklist
- [ ] User registration and login
- [ ] Create, read, update, delete genres
- [ ] Create, read, update, delete content
- [ ] Add and remove watch history
- [ ] Test search and filtering
- [ ] Password reset flow
- [ ] Permission enforcement
- [ ] Rate limiting

## 📊 Database Models

### User Profile
- One-to-One relationship with Django User
- Phone number (unique)
- Profile image
- Reset code for password recovery

### Content
- Title, Director, Description
- Many-to-Many relationship with Genres
- Thumbnail, Trailer, Video URLs
- Duration (in seconds)
- Release date
- Timestamps (created_at, updated_at)

### Genre
- Name (unique)

### WatchedHistory
- User (ForeignKey)
- Content (ForeignKey)
- Watched timestamp
- Soft delete flag

## 🔒 Permissions

Custom permission classes implemented:

- `IsSuperUser` - Only superusers
- `IsAuthenticated` - Authenticated users only
- `IsAuthenticatedOrReadOnly` - Read for all, write for authenticated
- `IsOwnerOrSuperuser` - Owner or superuser only
- `IsPremium` - Premium users only
- `TimeCheckerPermission` - Time-based access (9 AM - 6 PM)

## 🚦 Rate Limiting

Default rate limits:
- **Anonymous users**: 100 requests/day
- **Authenticated users**: 1000 requests/day

Configure in `settings.py`:
```python
REST_FRAMEWORK = {
    'DEFAULT_THROTTLE_RATES': {
        'anon': '100/day',
        'user': '1000/day',
    }
}
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Coding Standards
- Follow PEP 8 style guide
- Write descriptive commit messages
- Add tests for new features
- Update documentation as needed

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Asadbek Solijonov**
- Email: iamsolijonovasadbek@gmail.com
- GitHub: [@SolijonovAsadbek](https://github.com/SolijonovAsadbek)

## 🙏 Acknowledgments

- Django and Django REST Framework communities
- All contributors who have helped improve this project
- Netflix for inspiration

## 📞 Support

For support, email iamsolijonovasadbek@gmail.com or open an issue in the repository.

---

**Note**: This is a learning/portfolio project and not affiliated with Netflix Inc.
