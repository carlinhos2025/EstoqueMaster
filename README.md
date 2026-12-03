# EstoqueMaster

Sistema de controle de estoque desenvolvido em Node.js, utilizando Express para criação de uma API e armazenamento dos produtos em arquivo JSON.

## Funcionalidades

- Cadastrar produtos
- Listar produtos cadastrados
- Atualizar informações dos produtos
- Excluir produtos
- Registrar entrada de produtos no estoque
- Registrar saída de produtos no estoque
- Consultar produtos com estoque baixo
- Armazenar os produtos em arquivo JSON
- Gerar IDs curtos e únicos para os produtos

## Tecnologias utilizadas

- Node.js
- JavaScript
- Express
- Prompt Sync
- FS Promises
- JSON

## Estrutura do projeto

```text
EstoqueMaster/
├── data/
│   └── produtos.json
├── node_modules/
├── routes/
│   ├── index.js
│   └── produtos.js
├── services/
│   └── estoque.js
├── index.js
├── menu.js
├── package-lock.json
├── package.json
└── README.md
```

## Instalação

Clone o repositório:

```bash
git clone https://github.com/samuelribeiro-oi/EstoqueMaster.git
```

Entre na pasta do projeto:

```bash
cd EstoqueMaster
```

Instale as dependências:

```bash
npm install
```

## Execução

Para iniciar o servidor da API:

```bash
npm run dev
```

Para iniciar o sistema pelo terminal:

```bash
npm run menu
```

## Rotas da API

| Método | Rota | Descrição |
|---|---|---|
| GET | / | Página inicial da API |
| GET | /api/produtos | Lista todos os produtos |
| POST | /api/produtos | Cadastra um novo produto |
| PUT | /api/produtos/:id | Atualiza um produto |
| DELETE | /api/produtos/:id | Exclui um produto |
| POST | /api/produtos/:id/entrada | Registra entrada no estoque |
| POST | /api/produtos/:id/saida | Registra saída do estoque |
| GET | /api/estoque-baixo | Lista produtos com estoque baixo |

## Exemplos de requisições

### Cadastrar produto

Método: POST

Rota:

```text
/api/produtos
```

JSON:

```json
{
    "nome": "Teclado",
    "preco": 150,
    "quantidade": 20
}
```

### Atualizar produto

Método: PUT

Rota:

```text
/api/produtos/1
```

JSON:

```json
{
    "nome": "Teclado Gamer",
    "preco": 200,
    "quantidade": 30
}
```

### Excluir produto

Método: DELETE

Rota:

```text
/api/produtos/1
```

### Registrar entrada

Método: POST

Rota:

```text
/api/produtos/1/entrada
```

JSON:

```json
{
    "quantidade": 10
}
```

### Registrar saída

Método: POST

Rota:

```text
/api/produtos/1/saida
```

JSON:

```json
{
    "quantidade": 5
}
```

## Armazenamento de dados

Os produtos são armazenados no arquivo:

```text
data/produtos.json
```

Cada produto possui:

- ID
- Nome
- Preço
- Quantidade em estoque

## Desenvolvedor

Samuel Ribeiro, Carlos Renan.
```
