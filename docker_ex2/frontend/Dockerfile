# frontend

# Use Node 16 slim as base image
FROM node:16-slim

# Set working directory inside the container
WORKDIR /usr/src/app

# Copy all files from current directory into container
COPY . .

# Install Node dependencies
RUN npm install

# Expose port 3000 (default for frontend)
EXPOSE 3000

# Command to start the frontend
CMD ["npm", "start"]
