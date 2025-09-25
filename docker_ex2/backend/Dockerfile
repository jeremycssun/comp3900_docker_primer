# backend

# Use Python 3.8 slim as base image
FROM python:3.8-slim

# Set working directory inside the container
WORKDIR /usr/src/app

# Copy all files from current directory into container
COPY . .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Expose port 5000
EXPOSE 5000

# Command to run the backend
CMD ["python", "app.py"]
