# Lightweight Flask App 🐳

A minimal Flask web service running in a small (~20 MB) Docker container.

## Run locally
```bash
docker build -t lightweight-flask .
docker run -d -p 5000:5000 lightweight-flask
```

Visit: [http://localhost:5000](http://localhost:5000)

## Deploy
You can push this repo to GitHub and connect it to Docker Hub, Render, or any other CI/CD pipeline.
