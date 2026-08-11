FROM node:20
WORKDIR /app
Copy package*.json ./
RUN npm install
COPY . .
ARG VITE_API_URL
ENV VITE_API_URL=$VITE_API_URL
RUN npm run build
RUN apt update -y
RUN apt install nginx -y
RUN rm -r /var/www/html/*
RUN cp -r /app/dist/* /var/www/html/
EXPOSE 80
CMD ["nginx","-g","daemon off;"]
