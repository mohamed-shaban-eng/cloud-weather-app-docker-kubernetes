````markdown
# Cloud Weather Pro

A containerized full-stack Arabic weather application featuring a responsive web interface served by **Nginx**, a **Python Flask / Gunicorn** REST API, and a **PostgreSQL** database to persist recent search history. The project includes **Docker Compose** for local development, **Kubernetes** manifests for orchestration, and a **GitHub Actions** CI/CD pipeline.

## Features

- **Frontend:** Static, responsive HTML/CSS/JavaScript served via **Nginx** (no Node.js / `npm` build step required).
- **Backend:** REST API built with **Flask** and served by **Gunicorn**, fetching live weather data from **Open-Meteo** (no API key required).
- **Database:** **PostgreSQL** for storing recent weather search queries.
- **DevOps & Orchestration:** Containerized with Docker & Docker Compose, automated CI/CD workflow via GitHub Actions (`.github/workflows/docker-image.yml`), and ready-to-deploy **Kubernetes** manifests (`Kubernetes/`).

## Quick Start (Docker Compose on Windows PowerShell)

1. Clone the repository and navigate into the project directory:
   ```powershell
   git clone [https://github.com/mohamed-shaban-eng/cloud-weather-app-docker-kubernetes.git](https://github.com/mohamed-shaban-eng/cloud-weather-app-docker-kubernetes.git)
   cd cloud-weather-app-docker-kubernetes
   ```
````

2. Create your environment file from the example template:

```powershell
Copy-Item .env.example .env

```

3. Open `.env` and set a strong, random password for `POSTGRES_PASSWORD`.
4. Validate the Compose configuration and start the services:

```powershell
docker compose config
docker compose up --build -d

```

5. Open your browser and visit: [http://localhost:8080](http://localhost:8080)

## Troubleshooting & Management

Check container status and view logs:

```powershell
docker compose ps
docker compose logs -f
docker compose logs -f backend

```

Stop all services while keeping database data intact:

```powershell
docker compose down

```

> **Warning:** Running `docker compose down -v` will permanently delete the PostgreSQL volume and all saved search history.

## Kubernetes Deployment

Kubernetes deployment manifests for both the frontend and backend are located in the `Kubernetes/` directory:

```powershell
kubectl apply -f Kubernetes/

```

## Security Notes

- Never commit or share your `.env` file (it is excluded via `.gitignore`).
- PostgreSQL is not exposed on a host port; communication happens internally over the Docker network.
- This setup is intended for local/educational use. Before deploying to production, enable HTTPS, add rate limiting, and regularly scan and update container images.
- Weather data is powered by **Open-Meteo** and does not require an API key.

## Author

**Mohamed Shaban**

- GitHub: [@mohamed-shaban-eng](https://github.com/mohamed-shaban-eng)

```

```
