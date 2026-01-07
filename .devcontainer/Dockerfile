# Imagem base com Node.js 20 e ferramentas de sistema já inclusas
FROM mcr.microsoft.com/devcontainers/javascript-node:20

# Mudar para root para instalar o Java
USER root

# Instalar o OpenJDK 17
RUN apt-get update && apt-get install -y \
    #openjdk-17-jdk \
    && apt-get clean -y && rm -rf /var/lib/apt/lists/*

# Instalar o Angular CLI globalmente
RUN npm install -g @angular/cli

# Voltar para o usuário padrão da imagem por segurança
USER node
