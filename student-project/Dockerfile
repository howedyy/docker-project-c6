#1. Base image: Alpine Linux variant reduce attack surface and image size
FROM node:20-alpine

#2. Define isolated execution directory inside the container
WORKDIR /app

#3. Cache Optimization: Copy package descriptors before application code
COPY package.json ./

#4. Install production dependencies 
RUN npm install

#5. Copr remaining app files into the image layer 
COPY . . 

#6. Informational port documentation 
EXPOSE 3000

#7. Execution command using Exec Form 
CMD ["npm", "start"]

