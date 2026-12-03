# CampusConnect ML Service

FastAPI microservice serving the CampusConnect placement predictor model.

## Local development

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
python train.py
uvicorn main:app --reload --port 8000
```

## Tests

```bash
pytest
```

## Docker

```bash
docker build -t ml-service:1.0 .
docker run --rm -p 8000:8000 ml-service:1.0
```

Hosted on free plans: the first load can take up to a minute.
