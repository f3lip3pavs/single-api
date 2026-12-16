# Single — API de e-commerce

Back-end de estudo de um e-commerce voltado para desktop. O nome "Single" vem da ideia de algo singular: os produtos cadastrados seguem uma única regra, serem completamente inúteis. É um experimento para praticar a construção de uma API completa.

## Tecnologias

- TypeScript e Node.js
- Express
- PostgreSQL (driver `pg`), com script de migration próprio
- Autenticação com JSON Web Token (JWT)

## O que o projeto contempla

- Classes e interfaces de usuários, produtos e pedidos
- Rotas e controllers de usuários, produtos e pedidos
- Rota e controller de autenticação
- Migration do banco de dados

## Status

Em desenvolvimento. A rota de autenticação já valida o usuário; o próximo passo é gerar o token e proteger as rotas de usuário com ele.

## Como rodar localmente

`npm install`, `npm run migration` e `npm run dev`. É preciso um PostgreSQL acessível e as variáveis de ambiente configuradas em um arquivo `.env`.
