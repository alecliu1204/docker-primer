# Use Node.js 14 base image
FROM node:20

# Set working directory inside container
WORKDIR /usr/src/app

# Copy all files into the container
COPY . .

# Install dependencies using yarn
RUN yarn install

# Expose port 3000 (frontend container port)
EXPOSE 3000

# Command to run the frontend
CMD ["yarn", "start"]
