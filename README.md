# Encurtador de URLs API

Uma API REST simples e eficiente para encurtamento de URLs, desenvolvida com **Node.js**, **TypeScript**, **Express**, **MongoDB** e **Typegoose**.

## 🚀 Tecnologias Utilizadas

- **TypeScript** - Superconjunto de JavaScript que adiciona tipagem estática.
- **Express** - Framework web rápido e minimalista para Node.js.
- **Mongoose & Typegoose** - Modelagem de objetos elegante para MongoDB usando classes TypeScript.
- **Shortid** - Biblioteca para geração de hashes únicos e curtos.
- **Dotenv** - Carregamento de variáveis de ambiente a partir de um arquivo `.env`.

---

## 🔧 Configuração e Instalação

1. Instale as dependências do projeto:
   ```bash
   npm install
   ```

2. Crie um arquivo `.env` na raiz do projeto contendo as suas variáveis de ambiente. Você pode se basear no arquivo `.env.example`:
   ```env
   PORT=5000
   API_URL=http://localhost:5000
   MONGO_CONNECTION=mongodb+srv://<usuario>:<senha>@seu-cluster.mongodb.net/?appName=Cluster0
   ```

---

## 🏃 Como Executar o Projeto

1. Inicie o compilador do TypeScript em modo de observação (watch mode) para compilar os arquivos `.ts` para a pasta `/dist`:
   ```bash
   npm run build:watch
   ```

2. Em outro terminal, inicie o servidor de desenvolvimento com Nodemon:
   ```bash
   npm run dev
   ```

A API estará disponível em `http://localhost:5000`.

---

## 🛣️ Rotas da API

### 1. Encurtar uma URL
- **Rota:** `POST /shorten`
- **Corpo da Requisição (JSON):**
  ```json
  {
    "originURL": "https://sua-url-longa.com/com-caminho-complexo"
  }
  ```
- **Resposta (JSON):**
  ```json
  {
    "originURL": "https://sua-url-longa.com/com-caminho-complexo",
    "hash": "1ZcgaUupY",
    "shortURL": "http://localhost:5000/1ZcgaUupY"
  }
  ```

### 2. Redirecionar para URL Original
- **Rota:** `GET /:hash`
- **Exemplo:** `GET http://localhost:5000/1ZcgaUupY`
- **Descrição:** Redireciona o navegador automaticamente para a URL original associada ao hash fornecido.
