# Ingestão PokéAPI para MongoDB

Exercício acadêmico de consumo de API pública e armazenamento em banco NoSQL.

## Problema
Consultar uma API pública, importar uma quantidade relevante de registros e permitir consultas sobre os dados armazenados.

## Arquitetura
- Script Python (`main.py`) faz requisição GET à PokéAPI (`limit=151`, os 151 pokémons de Kanto).
- Os nomes retornados são inseridos no MongoDB, banco `pokemon_db`, coleção `pokedex`.
- Ao final, o script lista os pokémons a partir da coleção.
- `docker-compose.yml` sobe MongoDB e mongo-express para desenvolvimento local.

## Stack
Python, Requests, PyMongo, MongoDB, Docker e Docker Compose.

## Como rodar
1. Copie `.env.example` para `.env` e ajuste os valores locais.
2. Suba os serviços: `docker compose up -d`.
3. Execute a ingestão no ambiente Python com `requests` e `pymongo` instalados: `python main.py`.
4. O mongo-express local fica em `http://localhost:8081/`.

## Aprendizados
Consumo de API REST, inserção em banco documental e containerização de serviços de apoio.

## Segurança
A string de conexão vem da variável `MONGODB_URI`; credenciais do Docker Compose vêm de variáveis de ambiente. Não versione `.env`.
