# Flask Docker App

A simple Flask web application containerized with Docker.

## 📁 Project Structure

```
flask-docker-app/
├── app.py             # Flask application
├── requirements.txt   # Python dependencies
├── Dockerfile         # Docker image instructions
├── .gitignore         # Files to exclude from Git
└── README.md          # Project documentation
```

## 🚀 Getting Started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed on your machine
- [Git](https://git-scm.com/) installed

### Run Locally (without Docker)

```bash
# Install dependencies
pip install -r requirements.txt

# Start the app
python app.py
```

Visit: http://localhost:5000

### Run with Docker

```bash
# Build the Docker image
docker build -t flask-docker-app .

# Run the container
docker run -p 5000:5000 flask-docker-app
```

Visit: http://localhost:5000

## 🛣️ API Endpoints

| Method | Endpoint  | Description         |
|--------|-----------|---------------------|
| GET    | `/`       | Returns hello world |
| GET    | `/health` | Health check        |

## 🛠️ Built With

- [Python 3.11](https://www.python.org/)
- [Flask 3.0](https://flask.palletsprojects.com/)
- [Docker](https://www.docker.com/)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).