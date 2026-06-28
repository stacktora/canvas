# Procfile — for Foreman / Honcho / Overmind (Docker-free process mgmt)
web: uvicorn app.main:app --reload --host 0.0.0.0
worker: celery -A app.worker worker -l info
