# Controle-de-gastos
Este projeto foi desenvolvido com o intuito de facilitar a gestão de financas pessoais, possibilitando ao usuário adicionar despesas e valores gastos ao mês para controlar suas finanças.

Tecnologias Utilizadas:
Frontend:
React - Biblioteca para interfaces

CSS3 - Estilização completa

HTML5 - Estrutura semântica

Backend:
Node.js - Runtime JavaScript

Express - Framework web

File System - Persistência em JSON

📋 Pré-requisitos
Antes de começar, você precisa ter instalado em sua máquina:

- Node.js (versão 14 ou superior)

- NPM (geralmente vem com Node.js)

- Git (para clonar o repositório

Verifique se estão instalados: rode esses comandos no terminal do VScode
# Verificar Node.js
node --version

# Verificar NPM
npm --version

# Verificar Git
git --version

Após isso, vamos rodar o projeto, execute os seguintes comandos:
Primeiro inicie o backend.
# 1. Navegar para a pasta backend
cd controle-gastos/backend

# 2. Instalar dependências (primeira vez)
npm install

# 3. Executar o servidor backend
node server.js

Após isso, inicie do frontend.
# 1. Abrir NOVO terminal e navegar para frontend
cd controle-gastos/frontend

# 2. Instalar dependências (primeira vez)
npm install

# 3. Executar o frontend
npm start (clique no link se não abrir a página automaticamente)

Funcionalidades do Sistema
-  Adicionar despesas - Formulário com descrição, valor, categoria e data
-  Listar despesas - Visualizar todas as despesas cadastradas
-  Excluir despesas - Remover despesas individualmente
-  Cálculo automático - Soma total dos gastos
-  Categorização - Organização por categorias (Alimentação, Transporte, etc.)
-  Interface responsiva - Funciona em desktop e mobile
-  Validação de dados - Formulários validados

 Categorias Disponíveis
-  Alimentação - Refeições, supermercado

-  Transporte - Combustível, Uber, ônibus

-  Moradia - Aluguel, contas de casa

-  Lazer - Cinema, jogos, passeios

- Saúde - Consultas, medicamentos

-  Educação - Cursos, livros

-  Outros - Demais gastos

-  Comandos Úteis
