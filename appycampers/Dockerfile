# Use the official Python 3.12 image as our base.
FROM python:3.12

# Set the working directory within the container.
WORKDIR /app

# Install uv to manage our Python dependencies.
RUN pip install uv

# Copy our project files into the container.
COPY . .

# Install the project's dependencies using uv.lock, excluding dev dependencies.
RUN uv sync --locked --no-dev

# Move into the src directory where server.py is located.
WORKDIR /app/src

# Specify the port our application listens on.
EXPOSE 80

# Start the Flask application using Gunicorn without reinstalling dependencies.
CMD ["uv", "run", "--no-sync", "gunicorn", "server:app", "--bind", "0.0.0.0:80", "--threads", "4"]