# Kontaktformular-Backend – schlankes Node-Image (arm64-kompatibel für Raspberry Pi 5)
FROM node:24-alpine

WORKDIR /app

# Nur Manifeste kopieren -> Layer-Caching für Dependencies.
# npm ci installiert exakt die Versionen aus package-lock.json.
COPY package.json package-lock.json ./
RUN npm ci --omit=dev --no-audit --no-fund

COPY server.js ./

# Als non-root laufen
USER node

ENV NODE_ENV=production
EXPOSE 3000

CMD ["node", "server.js"]
