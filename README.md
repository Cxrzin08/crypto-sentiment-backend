# Crypto Sentiment Backend - API para Sentimento de Mercado de Criptomoedas

## Propósito do Serviço
Este repositório contém o backend do projeto Crypto Sentiment, responsável pela lógica de negócios, armazenamento de votos, agregação de sentimentos e histórico. Usa Node.js com Express para APIs REST, integrando MongoDB para dados persistentes e Firebase para autenticação. Dockerizado para fácil deploy e escalabilidade.

## Instruções de Configuração e Execução
1. Clone o repositório: `git clone https://github.com/seuusuario/crypto-sentiment-backend.git`
2. Instale dependências: `npm install`
3. Rode localmente: `npm run dev` (com nodemon).
4. Para Docker:
   - Build: `docker build -t crypto-backend .`
   - Run: `docker run -d -p 5000:5000 -e MONGO_URI=seu_mongo_uri crypto-backend`
5. Acesse APIs em http://localhost:5000 (ex: POST /vote para votar).

## Pré-requisitos
- Node.js 14+.
- MongoDB (local ou Atlas).
- Docker.
- Conta Firebase para auth.

## Variáveis de Ambiente Necessárias
- `MONGO_URI`: URI de conexão com MongoDB.
- `PORT`: Porta do servidor (default: 5000).
- `FIREBASE_SERVICE_ACCOUNT`: JSON de credenciais Firebase.
- `JWT_SECRET`: Chave secreta para tokens JWT.

## Outras Informações Relevantes
- Stack: Express, Mongoose para MongoDB, Firebase Admin SDK.
- Funcionalidades Backend Iniciais: Endpoints para votação (/vote), agregação (/sentiment), histórico (/history). Lógica para calcular índice de sentimento (média ponderada).
- Segurança: Autenticação JWT, validação de inputs.
- Testes: Use Mocha/Chai.
- Deploy: Pode ser deployado em Heroku ou Vercel, mas Docker facilita Kubernetes.

Logs e erros: Veja pasta `/logs`.