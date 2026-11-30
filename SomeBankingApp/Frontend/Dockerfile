# ---Build stage ---
FROM node AS build

RUN apt-get update && apt-get install -y git 
RUN git clone -b develop https://github.com/mmenapace/SomeBankingApp /src

WORKDIR /src/frontend

RUN npm i
RUN ./node_modules/.bin/ng build

# --- Runtime stage ---
FROM nginx
COPY --from=build /src/frontend/dist/*/browser /usr/share/nginx/html