# alexa-claude

Backend serverless de uma Alexa Skill que usa **Claude (Anthropic)** como cérebro, deixando a Alexa menos burra.

## Origem
Fork do [jackmcguire1/alexa-chatgpt](https://github.com/jackmcguire1/alexa-chatgpt). O nome original era enganoso — o projeto suporta vários provedores (OpenAI, Google, Anthropic, Cloudflare, Bedrock). Aqui usamos **só Anthropic Claude**.

## Stack
- **Go 1.26+**
- **AWS Lambda** (receiver + worker)
- **AWS SQS** (fila pra contornar timeout de 8s da Alexa)
- **AWS SAM** (`template.yaml`) pra deploy

## Arquitetura
1. Alexa → Lambda receiver (intent)
2. Receiver → SQS request queue
3. Worker Lambda consome → chama Anthropic API → escreve em SQS response queue
4. Receiver faz poll na response queue → devolve pra Alexa em SSML

## Setup (TODO)
- [ ] Configurar `ANTHROPIC_API_KEY` no Lambda (NÃO setar `OPENAI_API_KEY` etc — só Claude)
- [ ] AWS CLI + SAM CLI instalados e configurados (`aws configure`)
- [ ] `sam build && sam deploy --guided` na primeira vez
- [ ] Criar skill no Alexa Developer Console apontando pro ARN do Lambda
- [ ] Importar `skill.json` no console da Alexa

## Custos
- **Anthropic API**: pay-per-use. Haiku 4.5 ~$1/$5 por milhão tokens in/out — centavos por mês pra uso doméstico.
- **AWS Lambda + SQS**: free tier cobre uso pessoal.
- **OpenAI**: NÃO usar. Não setar a key e fica zero.

## Comandos
```bash
sam build
sam deploy --guided    # primeira vez
sam deploy             # subsequentes
go test ./...
```

## Regras
- Não commitar chaves. Usar variáveis de ambiente do Lambda ou AWS Secrets Manager.
- Default de modelo pra voz: **Claude Haiku 4.5** (latência baixa). Sonnet/Opus se quiser mais inteligência (mas cuidado com timeout de 8s da Alexa).
