FROM node:20
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npx prisma generate
#Run npx prisma db push
RUN npm run build
#CMD ["npm","run","start"]
#CMD ["node","build/index.js"]
EXPOSE 8080
#CMD ["sh", "-c", "npx prisma db push && npm run start"]
CMD ["sh", "-c", "npx prisma db push && node build/index.js"]
