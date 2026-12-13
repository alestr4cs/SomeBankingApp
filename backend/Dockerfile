FROM python:3.12-slim
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends git && rm -rf /var/lib/apt/lists/*
RUN git clone --depth 1 -b develop https://github.com/mmenapace/SomeBankingApp.git /tmp/repo
WORKDIR /tmp/repo/backend
RUN pip install --no-cache-dir -r requirements.txt "fastapi[standard]"
EXPOSE 8000
CMD ["fastapi", "run", "main.py", "--host", "0.0.0.0", "--port", "8000"]
