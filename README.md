#Exercício.: Subir uma aplicação react do zero e disponibiliza-la no github actions
Elaborar um criando que suba uma aplicação react para integrar com um ferramenta de CI (circle ci, github actions)

##Configurar ambiente
# Download and install nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

# in lieu of restarting the shell
\. "$HOME/.nvm/nvm.sh"

# Download and install Node.js:
nvm install 20

# Verify the Node.js version:
node -v # Should print "v20.19.6".

# Verify npm version:
npm -v # Should print "10.8.2".

#1. Criando um projeto
npx create-next-app@latest

#2. Criar repositório e conectar à ele
git remote add origin git@github.com:Izuguchi/1st-pipeline-pages.git
git branch -M main
git push -u origin main
