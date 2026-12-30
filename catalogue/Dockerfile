FROM node:24.23.0
#create the work directory and move inside /app
EXPOSE 8080
WORKDIR /app
COPY packege.json ./
COPY *.js ./
RUN npm install
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node", "server.js"]
