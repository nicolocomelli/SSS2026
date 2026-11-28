# ---Build stage ---
FROM node AS build
WORKDIR /app
# copiamo il contesto
COPY . .
RUN npm i
# dentro la cartella ./node_modules/.bin troviamo l'eseguibile di ng
RUN ./node_modules/.bin/ng build

# --- Runtime stage ---
FROM nginx
COPY --from=build /app/dist/SomeBankingFrontend/browser /usr/share/nginx/html