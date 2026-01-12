# Django on Render

A simple Django project configured for deployment on [Render.com](https://render.com).

## Local Development

### 1. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Set up environment variables

Create a `.env` file in the project root:

```env
DEBUG=True
SECRET_KEY=your-secret-key-here
```

### 4. Run migrations

```bash
python manage.py migrate
```

### 5. Start the development server

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000` to see your app.

## Deploy to Render

### Option 1: Using render.yaml (Blueprint)

1. Push this code to a GitHub repository
2. Go to [Render Dashboard](https://dashboard.render.com)
3. Click **New** → **Blueprint**
4. Connect your GitHub repository
5. Render will automatically detect `render.yaml` and set up your services

### Option 2: Manual Setup

1. Push this code to a GitHub repository
2. Go to [Render Dashboard](https://dashboard.render.com)
3. Create a new **PostgreSQL** database (free tier available)
4. Create a new **Web Service**:
   - **Build Command:** `./build.sh`
   - **Start Command:** `gunicorn core.wsgi:application`
5. Add environment variables:
   - `DATABASE_URL`: Copy from your PostgreSQL database
   - `SECRET_KEY`: Generate a secure random string
   - `PYTHON_VERSION`: `3.11.7`

## Project Structure

```
rutr/
├── core/               # Django project settings
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── home/               # Main app
│   ├── views.py
│   └── urls.py
├── templates/          # HTML templates
├── static/             # Static files (CSS, JS, images)
├── build.sh            # Render build script
├── render.yaml         # Render blueprint config
├── requirements.txt    # Python dependencies
└── manage.py
```

## Tech Stack

- **Django 5.0** - Web framework
- **Gunicorn** - WSGI HTTP server
- **WhiteNoise** - Static file serving
- **PostgreSQL** - Database (on Render)
- **SQLite** - Local development database

