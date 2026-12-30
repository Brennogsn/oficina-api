# Oficina API

API de estudo para uma oficina mecânica: clientes, carros e serviços. Feita com Node.js, Express e PostgreSQL. Ainda não está publicada na internet.

## Rodando localmente

1. `npm install`
2. Crie um banco PostgreSQL com as tabelas descritas em [docs/database.md](docs/database.md).
3. Copie `.env.example` para `.env` e preencha com os dados do seu banco.
4. `node src/server.js` (abre em http://localhost:3000)

## Documentação

- [Rotas](docs/API.md)
- [Banco de dados](docs/database.md)
- [Regras](docs/regras.md)
