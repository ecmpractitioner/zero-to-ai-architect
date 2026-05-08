#use official Python runtime as a parent image
FROM python:3.11-slim

# Set the working directory in the container
WORKDIR /app

# Install the system dependencies
RUN apt-get update && apt-get install -y \
    build-essential \
    curl \
    git \
    && rm -rf /var/lib/apt/lists/*

# Install core AI libraries
RUN pip install --no-cache-dir \
    numpy==1.26.0 \
    pandas==2.1.1 \
    matplotlib==3.8.0 \
    scikit-learn==1.3.1 \
    jupyterlab

# Install code-server
RUN curl -fsSL https://code-server.dev/install.sh | sh

# Make ports available for jupyter and code-server
EXPOSE 8888 8080

# Start code-server
CMD ["code-server", "--host", "0.0.0.0", "--port", "8080", "--auth", "none"]
