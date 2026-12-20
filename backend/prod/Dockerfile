FROM python:3.11-slim
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    FLASK_ENV=production
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt gunicorn
COPY . .
RUN useradd -m appuser && chown -R appuser /app
USER appuser
EXPOSE 3002
# Prod: Gunicorn WSGI server, 2 workers, non-root user, logs to stdout
CMD ["gunicorn", "--bind", "0.0.0.0:3002", "--workers", "2", "--access-logfile", "-", "--error-logfile", "-", "app:app"]
