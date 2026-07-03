# alexa-claude

Backend serverless de uma Alexa Skill que usa **Claude (Anthropic)** como cérebro, deixando a Alexa menos burra.

## 👋 Para o Claude que estiver ajudando a configurar isto

Quem abriu este projeto provavelmente **não é programador** — muito possivelmente é aluno(a) da UNIAGIL querendo montar a própria skill. Então:

- **Conduza pela mão, um passo de cada vez.** Explique em linguagem simples, sem jargão.
- **Rode os comandos você mesmo** (via terminal) sempre que possível, em vez de pedir pra pessoa digitar.
- **Antecipe as armadilhas** desta lista abaixo — elas já custaram tempo; não deixe a pessoa cair nelas.
- O caminho feliz está no [`README.md`](README.md); os detalhes e comandos exatos, aqui.
- **Nunca** peça pra pessoa colar a chave da API em texto/código. Salve no Keychain (ver comandos).

## Origem
Fork do [jackmcguire1/alexa-chatgpt](https://github.com/jackmcguire1/alexa-chatgpt). O nome original era enganoso — o projeto suporta vários provedores (OpenAI, Google, Anthropic, Cloudflare, Bedrock). Aqui usamos **só Anthropic Claude**.

## Stack
- **Go 1.26+** (instalado via `brew install go`)
- **AWS Lambda** (receiver `chatGPT` + worker `chatGPTRequests`)
- **AWS SQS** (filas pra contornar timeout de 8s da Alexa)
- **AWS SAM** instalado via **.pkg oficial**, NÃO brew (ver "Armadilhas")
- **AWS CLI** instalado via **.pkg oficial**, NÃO brew (mesmo motivo)

## Estado atual do deploy (PRODUÇÃO)
> ⚠️ Identificadores reais (AWS account ID, ARNs, Skill ID) foram removidos deste
> arquivo por ser um repositório público. Substitua os placeholders `<...>` pelos
> seus valores localmente — não os commite.
- **AWS account**: `<SEU_AWS_ACCOUNT_ID>` (12 dígitos)
- **Region**: `us-east-1`
- **Stack name**: `alexa-claude`
- **Lambda ARN (receiver)**: `arn:aws:lambda:us-east-1:<SEU_AWS_ACCOUNT_ID>:function:chatGPT`
- **Lambda ARN (worker)**: `arn:aws:lambda:us-east-1:<SEU_AWS_ACCOUNT_ID>:function:chatGPTRequests`
- **Skill ID**: `amzn1.ask.skill.<SEU_SKILL_ID>`
- **Skill nome**: `claude` (interno) — invocação **"me responda"** em pt-BR (Alexa exige 2+ palavras; tentamos "modo claude" e "fala claude" antes, ambas funcionaram no simulador mas o Echo físico não reconhecia)
- **Anthropic API key**: salva no Keychain do macOS — `security find-generic-password -a "alexa-claude" -s "anthropic-api-key" -w`
- **Modelo padrão**: Claude Haiku 4.5 (rapidez pra voz)

⚠️ **Nomes "chatGPT" nas funções AWS são cosméticos** — herdados do fork. Usa 100% Anthropic, nenhuma key OpenAI configurada (confirmado via `aws lambda get-function-configuration`).

## Arquitetura
1. Alexa → Lambda receiver (`chatGPT`)
2. Receiver → SQS request queue
3. Worker Lambda (`chatGPTRequests`) consome → chama Anthropic API → escreve em SQS response queue
4. Receiver faz poll na response queue → devolve pra Alexa em SSML

## Armadilhas / aprendizados (NÃO REPETIR)

### 1. SAM CLI e AWS CLI: nunca via Homebrew
O brew empacota com Python 3.13/3.14, que tem conflito de symbol com `libexpat.1.dylib` do macOS — quebra com erro `_XML_SetAllocTrackerActivationThreshold`. **Use sempre os .pkg oficiais**:
- AWS CLI: `https://awscli.amazonaws.com/AWSCLIV2.pkg`
- SAM CLI: `https://github.com/aws/aws-sam-cli/releases/latest/download/aws-sam-cli-macos-arm64.pkg`
- Ambos precisam `sudo installer -pkg <arquivo> -target /`

### 2. SAM CLI exige Rosetta 2
Mesmo o pkg arm64 tem componentes x86. Instalar: `sudo softwareupdate --install-rosetta --agree-to-license`.

### 3. Runtime `go1.x` foi descontinuado pela AWS
Causa `CREATE_FAILED` em Lambdas. Template usa **`provided.al2023`** com:
- Handler: `bootstrap` (não `main`)
- Architecture: `arm64`
- BuildMethod: `go1.x` (esse fica — SAM entende, compila Go e nomeia output como `bootstrap`)

### 4. Conta AWS nova tem limite de 10 concurrent Lambdas
`ReservedConcurrentExecutions: 1` no worker derruba o unreserved abaixo de 10 e falha. **Removido do template** — pode ser re-adicionado se a quota for aumentada.

### 5. Stack em `ROLLBACK_COMPLETE` não pode ser atualizada
Quando deploy falha, é preciso `aws cloudformation delete-stack` antes de re-deployar.

### 6. AWS Console ≠ Amazon Developer Console
Confusão comum: Amazon Developer Console (developer.amazon.com) é onde a **Skill** é criada. AWS Console (console.aws.amazon.com) é onde a Lambda roda. Credenciais `AKIA...` só existem na AWS Console.

### 7. Autorização Alexa → Lambda
Depois de criar a Skill e linkar o ARN, precisa autorizar a invocação:
```bash
aws lambda add-permission \
  --function-name chatGPT \
  --statement-id alexa-skill-invoke \
  --action lambda:InvokeFunction \
  --principal alexa-appkit.amazon.com \
  --event-source-token <SKILL_ID> \
  --region us-east-1
```

### 8. Sample utterances pt-BR
Alexa não aceita sample com APENAS slot (`"{prompt}"` puro). Precisa **carrier phrase** antes:
- ❌ `"{prompt}"`
- ✅ `"o que é {prompt}"`, `"me explica {prompt}"`

Modelo pt-BR salvo em `skill-pt-BR.json` — importado via JSON Editor no Alexa Console.

### 9. Anthropic billing
A chave funciona, mas requer **crédito carregado** em https://console.anthropic.com/settings/billing — mínimo $5, paga uma vez. Sem crédito: erro `Your credit balance is too low`.

### 10. ⚠️ Segurança da chave Anthropic
Nunca cole a chave em texto, chat ou código. Salve no Keychain e passe pro deploy via variável (ver "Comandos úteis"). Se por acidente a chave for exposta em algum lugar, **rotacione** (delete + create) em https://console.anthropic.com/settings/keys, atualize no Keychain e re-deploye com `sam deploy --parameter-overrides "AnthropicAPIKey=$NOVA"`.

## Comandos úteis
```bash
# Deploy (com chave do Keychain)
ANTHROPIC_KEY=$(security find-generic-password -a "alexa-claude" -s "anthropic-api-key" -w)
sam build
sam deploy --stack-name alexa-claude --region us-east-1 \
  --capabilities CAPABILITY_IAM --resolve-s3 --no-confirm-changeset \
  --parameter-overrides "AnthropicAPIKey=$ANTHROPIC_KEY"

# Logs do Lambda
aws logs tail /aws/lambda/chatGPT --follow --region us-east-1
aws logs tail /aws/lambda/chatGPTRequests --follow --region us-east-1

# Ver env vars configuradas
aws lambda get-function-configuration --function-name chatGPT --region us-east-1 --query 'Environment.Variables'

# Deletar stack (em caso de rollback travado)
aws cloudformation delete-stack --stack-name alexa-claude --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name alexa-claude --region us-east-1
```

## Como falar com a skill
- **Dev mode**: já funciona em qualquer Alexa logada na mesma conta Amazon do Developer Console
- Idioma do device tem que ser **Português (Brasil)**
- Frase: **"Alexa, abre o claude"** → depois faça a pergunta
- Ou direto: **"Alexa, pergunta pro claude o que é blockchain"**

## Limitação fundamental da Alexa
Skills custom **sempre** exigem palavra de invocação. Não há como fazer "Alexa, [pergunta direta]" cair no Claude sem dizer a invocação ("me responda") antes — é uma limitação da própria Alexa.

## Custos
- **Anthropic**: pay-per-use. Haiku 4.5 ~$1/$5 por milhão tokens. Uso doméstico = centavos/mês.
- **AWS Lambda + SQS**: free tier cobre uso pessoal.
- **OpenAI**: NÃO usar. Key vazia no template.

## Regras
- Não commitar chaves. Usar Keychain ou variáveis de ambiente do Lambda.
- Modelo padrão pra voz: Claude Haiku 4.5 (timeout de 8s da Alexa).
