FROM node:22

WORKDIR /server

COPY package*.json /server/
RUN npm install --include=dev                                                    

COPY . .

EXPOSE 8080

CMD [ "npm","run","dev" ]






