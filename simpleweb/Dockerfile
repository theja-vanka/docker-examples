# Specify a base image
FROM node:14-alpine

# Specify working directory
WORKDIR /usr/app

# Install necessary packages
COPY ./package.json ./
RUN npm install

# Copy application files
COPY ./ ./

# Default command to run when starting the container
CMD ["npm", "start"]