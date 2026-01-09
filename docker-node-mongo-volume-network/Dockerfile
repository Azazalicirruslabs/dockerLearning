FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
# This Dockerfile sets up a Node.js application using the official Node.js 18 Alpine image.
# It installs dependencies, copies the application code, exposes port 3000, and starts the app using npm.
