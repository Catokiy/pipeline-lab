FROM python:3.12-slim

RUN apt-get update \
    && apt-get install --only-upgrade -y --no-install-recommends \
        libc-bin libssl3t64 openssl libzstd1 login passwd \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8000
CMD ["python", "-m", "flask", "--app", "app", "run", "--host", "0.0.0.0", "--port", "8000"]
