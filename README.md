# 🎙️ alexa-claude — deixe a sua Alexa inteligente com o Claude

Backend *serverless* de uma **Alexa Skill** que usa o **Claude (Anthropic)** como cérebro. Você fala com a sua Alexa normalmente e quem responde é o Claude — bem mais esperto que a Alexa padrão.

> **Adaptação para Claude e manual de configuração por [Ana G. Soares](https://instagram.com/ana.gsoares) — [UNIAGIL](https://uniagil.com).** Baseado no projeto original [jackmcguire1/alexa-chatgpt](https://github.com/jackmcguire1/alexa-chatgpt), que suporta vários provedores (OpenAI, Google, Cloudflare, Bedrock); **aqui a configuração é 100% Anthropic Claude**.

Este README é um **manual passo a passo, do zero**, para você (ou um aluno) subir a sua própria versão. Foi escrito a partir de um setup real em **macOS (Apple Silicon)** — incluindo todas as armadilhas que travam o caminho.

---

## ⚠️ Antes de começar: você precisa de crédito na API da Anthropic

A skill chama a API do Claude a cada pergunta, e essa API é **paga por uso**. A chave só funciona depois que você **carrega crédito** na conta:

1. Acesse **https://console.anthropic.com/settings/billing**
2. Adicione crédito — **mínimo US$ 5** (pagamento único, não é assinatura).

> Sem crédito carregado, a skill responde com o erro `Your credit balance is too low`, mesmo com a chave correta.
>
> 💡 O uso doméstico é barato: com o **Claude Haiku 4.5** (modelo padrão daqui), a conta fica em **centavos por mês**.

---

## 📋 Pré-requisitos

| O que | Para quê | Custo |
|---|---|---|
| Conta **AWS** | Rodar o backend (Lambda + SQS) | Free tier cobre uso pessoal |
| Conta **Amazon Developer** | Criar a Skill da Alexa | Grátis |
| **Chave da API Anthropic com crédito** | O cérebro (Claude) | Pago por uso (mín. US$ 5) |
| **macOS** (Apple Silicon) | Ambiente testado neste manual | — |
| **Go 1.26+** | Compilar o backend | Grátis |

---

## 🛠️ Passo 1 — Instalar as ferramentas (do jeito certo)

> 🚨 **Armadilha nº 1 — a mais importante.** **NÃO** instale a AWS CLI nem a SAM CLI pelo Homebrew. O `brew` as empacota com Python 3.13/3.14, que tem conflito de símbolo com o `libexpat.1.dylib` do macOS e quebra com o erro `_XML_SetAllocTrackerActivationThreshold`. **Use sempre os instaladores `.pkg` oficiais.**

```bash
# Go — esse pode ser via brew, sem problema
brew install go

# AWS CLI — .pkg oficial (NÃO brew)
curl -o AWSCLIV2.pkg https://awscli.amazonaws.com/AWSCLIV2.pkg
sudo installer -pkg AWSCLIV2.pkg -target /

# SAM CLI — .pkg oficial (NÃO brew)
curl -Lo aws-sam-cli.pkg https://github.com/aws/aws-sam-cli/releases/latest/download/aws-sam-cli-macos-arm64.pkg
sudo installer -pkg aws-sam-cli.pkg -target /
```

> 🚨 **Armadilha nº 2 — Rosetta 2.** Mesmo o `.pkg` arm64 da SAM CLI tem componentes x86. Se der erro ao rodar, instale o Rosetta:
> ```bash
> sudo softwareupdate --install-rosetta --agree-to-license
> ```

---

## 🔑 Passo 2 — Criar a chave da API Anthropic e guardá-la com segurança

1. Carregue o crédito (ver seção acima).
2. Crie a chave em **https://console.anthropic.com/settings/keys**.
3. **Nunca cole a chave em código nem commite.** Guarde no **Keychain do macOS**:

```bash
# Salva a chave no Keychain (cole a sua chave no lugar de sk-ant-...)
security add-generic-password -a "alexa-claude" -s "anthropic-api-key" -w "sk-ant-SUA_CHAVE_AQUI"

# Para ler depois:
security find-generic-password -a "alexa-claude" -s "anthropic-api-key" -w
```

---

## ☁️ Passo 3 — Configurar a AWS CLI

```bash
aws configure
# AWS Access Key ID:     <suas credenciais AKIA... do AWS Console>
# AWS Secret Access Key: <...>
# Default region:        us-east-1
```

> 🚨 **Armadilha nº 6.** Não confunda os dois consoles da Amazon:
> - **AWS Console** (`console.aws.amazon.com`) → onde a Lambda roda e onde ficam as credenciais `AKIA...`.
> - **Amazon Developer Console** (`developer.amazon.com`) → onde a **Skill** da Alexa é criada (Passo 5).

---

## 🚀 Passo 4 — Fazer o deploy do backend na AWS

O backend usa **AWS Lambda + SQS** (as filas contornam o timeout de 8 s da Alexa). Deploy via SAM:

```bash
# Puxa a chave do Keychain para uma variável temporária
ANTHROPIC_KEY=$(security find-generic-password -a "alexa-claude" -s "anthropic-api-key" -w)

sam build

sam deploy --stack-name alexa-claude --region us-east-1 \
  --capabilities CAPABILITY_IAM --resolve-s3 --no-confirm-changeset \
  --parameter-overrides "AnthropicAPIKey=$ANTHROPIC_KEY"
```

No fim, o SAM imprime o **ARN da Lambda `chatGPT`** — anote, você vai precisar dele no Passo 6.

> 🚨 **Armadilha nº 3 — runtime.** O runtime `go1.x` foi descontinuado pela AWS e causa `CREATE_FAILED`. Este projeto já usa **`provided.al2023`** com handler `bootstrap` e arquitetura `arm64` (configurado no `template.yaml`). Não precisa mexer — só saiba disso se for adaptar.

> 🚨 **Armadilha nº 4 — cota de contas AWS novas.** Conta nova tem limite de **10 execuções Lambda concorrentes**. Reservar concorrência no worker derruba o restante abaixo de 10 e o deploy falha. O `ReservedConcurrentExecutions` já foi **removido do template** por isso — só readicione se você aumentar a cota.

> 🚨 **Armadilha nº 5 — stack travada.** Se um deploy falha, a stack fica em `ROLLBACK_COMPLETE` e **não pode ser atualizada**. Apague antes de tentar de novo:
> ```bash
> aws cloudformation delete-stack --stack-name alexa-claude --region us-east-1
> aws cloudformation wait stack-delete-complete --stack-name alexa-claude --region us-east-1
> ```

> ℹ️ Os nomes de função `chatGPT` / `chatGPTRequests` são **cosméticos**, herdados do fork. A skill usa 100% Anthropic — nenhuma chave OpenAI é necessária.

---

## 🗣️ Passo 5 — Criar a Skill no Alexa Developer Console

1. Acesse **https://developer.amazon.com/alexa/console/ask** e clique em **Create Skill**.
2. **Nome da skill:** o que você quiser (ex.: `claude`) — é só o nome interno.
3. **Modelo:** escolha **Custom**.
4. **Hosting:** escolha **Provision your own** (a hospedagem é a sua Lambda na AWS).
5. **Idioma:** adicione **Português (Brasil)** nas configurações de idioma da skill.
6. **Nome de invocação (Invocation Name):**

   > 🚨 **Armadilha nº 7 — invocação precisa de 2+ palavras.** A Alexa não aceita invocação de uma palavra só. Neste projeto o nome usado é **`me responda`**. (Testamos "modo claude" e "fala claude": funcionaram no simulador, mas o Echo físico não reconhecia bem.)

7. **Importar o modelo de interação pronto:** na aba **Interaction Model → JSON Editor**, cole/importe o conteúdo do arquivo [`skill-pt-BR.json`](skill-pt-BR.json) deste repositório. Ele já traz os intents e as *sample utterances* em pt-BR prontos.

   > 🚨 **Armadilha nº 8 — sample utterances em pt-BR.** A Alexa **não aceita** uma utterance com apenas o slot (`"{prompt}"` puro). Toda frase precisa de uma **carrier phrase** antes:
   > - ❌ `"{prompt}"`
   > - ✅ `"o que é {prompt}"`, `"me explica {prompt}"`
   >
   > O `skill-pt-BR.json` já vem com isso resolvido.

8. Clique em **Build Model** e aguarde compilar.

---

## 🔗 Passo 6 — Ligar a Skill à sua Lambda

1. No Alexa Developer Console, aba **Endpoint**, escolha **AWS Lambda ARN** e cole o **ARN da Lambda `chatGPT`** (o que o SAM imprimiu no Passo 4).
2. Autorize a Alexa a invocar a Lambda (rode no terminal, trocando `<SKILL_ID>` pelo ID da sua skill — aparece no topo do Developer Console):

```bash
aws lambda add-permission \
  --function-name chatGPT \
  --statement-id alexa-skill-invoke \
  --action lambda:InvokeFunction \
  --principal alexa-appkit.amazon.com \
  --event-source-token <SKILL_ID> \
  --region us-east-1
```

---

## ✅ Passo 7 — Testar

- O idioma do seu dispositivo Echo (ou do app Alexa) precisa estar em **Português (Brasil)**.
- Em modo de desenvolvimento, a skill já funciona em qualquer Alexa logada na **mesma conta Amazon** do Developer Console.

Fale:

> **"Alexa, abre o me responda"** → depois faça a sua pergunta
>
> ou direto: **"Alexa, pergunta pro me responda o que é blockchain"**

---

## 🧯 Solução de problemas (resumo das armadilhas)

| Sintoma | Causa | Solução |
|---|---|---|
| `_XML_SetAllocTrackerActivationThreshold` | AWS/SAM CLI instalada via brew | Reinstale pelos `.pkg` oficiais (Passo 1) |
| SAM CLI não roda | Falta Rosetta 2 | `sudo softwareupdate --install-rosetta --agree-to-license` |
| `Your credit balance is too low` | Sem crédito na Anthropic | Carregue crédito em console.anthropic.com/settings/billing |
| Deploy dá `CREATE_FAILED` | Runtime `go1.x` | Usar `provided.al2023` (já configurado) |
| Deploy falha por concorrência | Cota de 10 Lambdas em conta nova | Remover `ReservedConcurrentExecutions` (já removido) |
| Stack não atualiza | `ROLLBACK_COMPLETE` | `delete-stack` antes de re-deployar (Passo 4) |
| Alexa não chama a Lambda | Falta `add-permission` | Rode o comando do Passo 6 |
| Invocação não funciona | Nome de 1 palavra só | Use 2+ palavras (ex.: "me responda") |

---

## 💰 Custos

- **Anthropic (Claude):** pago por uso. O Haiku 4.5 custa ~US$ 1 / US$ 5 por milhão de tokens (entrada/saída). Uso doméstico = centavos por mês. **Exige crédito carregado (mín. US$ 5).**
- **AWS (Lambda + SQS):** o free tier cobre tranquilamente o uso pessoal.

---

## 📚 Referência técnica completa

Este manual cobre o caminho Claude-only. O projeto original suporta muito mais (múltiplos provedores, geração de imagem, jogos, tradução). A documentação técnica completa em inglês está preservada em **[README.upstream.md](README.upstream.md)** e no repositório original: [jackmcguire1/alexa-chatgpt](https://github.com/jackmcguire1/alexa-chatgpt).

## ✍️ Créditos e autoria

- **Adaptação para Claude (Anthropic) e manual de configuração passo a passo:** [Ana G. Soares](https://instagram.com/ana.gsoares) — [UNIAGIL](https://uniagil.com), escola de gestão de projetos ágeis.
- **Projeto original:** [jackmcguire1/alexa-chatgpt](https://github.com/jackmcguire1/alexa-chatgpt), de [jackmcguire1](https://github.com/jackmcguire1).

## Licença

MIT — veja [LICENSE.md](LICENSE.md). Distribuído sob a mesma licença do projeto original.
