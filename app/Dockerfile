FROM python:3.11-slim

WORKDIR /app

COPY app.py requirements.txt ./
COPY templates/index.html /app/templates/

RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 5000
ENTRYPOINT ["python", "app.py"]