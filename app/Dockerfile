# Utiliser l'image Node.js officielle légère
FROM node:18-alpine

# Créer le dossier de travail dans le container
WORKDIR /app

# Copier uniquement package.json pour installer les dépendances d'abord (cache Docker)
COPY package.json ./

# Installer les dépendances
RUN npm install

# Copier le code source complet
COPY src/ ./src

# Exposer le port utilisé par l'application
EXPOSE 3000

# Commande de lancement
CMD ["npm", "start"]
