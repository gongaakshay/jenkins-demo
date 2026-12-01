# Flask Demo Application

A simple Flask application containerized with Docker for learning and practicing Flask, Docker, and CI/CD concepts.

## Project Structure

```text
flask-demo/
│
├── app.py
├── requirements.txt
├── Dockerfile
└── README.md
```

---

## Prerequisites

- Python 3.11+
- pip
- Docker (optional)

---

## Local Setup

### Clone the Repository

```bash
git clone <repository-url>
cd flask-demo
```

### Create a Virtual Environment

```bash
python -m venv venv
```

### Activate the Virtual Environment

Linux/macOS:

```bash
source venv/bin/activate
```

Windows:

```cmd
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
python app.py
```

Application will start on:

```text
http://localhost:5000
```

---

## Available Routes

### Home Page

```http
GET /
```

Response:

```text
Hello, Flask!
```

### About Page

```http
GET /about
```

Response:

```text
This is the About page.
```

---

## Docker Setup

### Build Docker Image

```bash
docker build -t flask-demo .
```

### Run Docker Container

```bash
docker run -d -p 5000:5000 --name flask-container flask-demo
