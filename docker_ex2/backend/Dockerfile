# Use Python 3.8 slim base image
FROM python:3.8-slim

# Set working directory inside container
WORKDIR /usr/src/app

# Copy all files from current directory into container
COPY . .

# Install Python dependencies from requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Expose port 5000 (the backend app port)
EXPOSE 5000

# Command to run the backend
CMD ["python", "app.py"]
