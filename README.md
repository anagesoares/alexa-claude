# 🎙️ alexa-claude — deixe a sua Alexa inteligente com o Claude

> **Adaptação para Claude e manual por [Ana G. Soares](https://instagram.com/ana.gsoares) — [UNIAGIL](https://uniagil.com).** Baseado no projeto original [jackmcguire1/alexa-chatgpt](https://github.com/jackmcguire1/alexa-chatgpt).

Faça a sua Alexa responder com a inteligência do **Claude (Anthropic)** em vez das respostas limitadas de sempre. Você pergunta qualquer coisa e quem responde é o Claude.

---

## 💡 Não é programador? Perfeito — é pra você mesmo

Este repositório foi feito pra você montar **com a ajuda do Claude Code**, conversando. Você **não precisa saber programar** nem decorar comando nenhum.

1. Instale o [Claude Code](https://docs.claude.com/en/docs/claude-code).
2. Baixe/abra esta pasta no Claude Code.
3. Peça, com essas palavras mesmo:

   > *"Me ajude a configurar essa skill da Alexa do zero, passo a passo. Vá me guiando e rode os comandos por mim."*

O Claude já conhece **cada etapa e cada detalhe técnico** deste projeto (está tudo no arquivo [`CLAUDE.md`](CLAUDE.md), que ele lê sozinho). Ele vai te conduzir. O passo a passo abaixo é só pra você entender o caminho — quem executa é o Claude. 🙂

---

## ✅ O que você precisa ter (uma vez só)

| O que | Onde conseguir | Custo |
|---|---|---|
| Conta **AWS** | [aws.amazon.com](https://aws.amazon.com) | Grátis pra criar (uso pessoal cabe no plano gratuito) |
| Conta **Amazon Developer** | [developer.amazon.com](https://developer.amazon.com) | Grátis |
| **Chave da API da Anthropic com crédito** | [console.anthropic.com](https://console.anthropic.com) | Pago — mín. **US$ 5** (ver abaixo) |
| Um **Mac** | — | — |

---

## ⚠️ O único custo obrigatório: crédito na API do Claude

A Alexa vai chamar o Claude a cada pergunta, e isso é pago por uso. A chave só funciona depois que você **coloca crédito** na conta:

1. Acesse **[console.anthropic.com/settings/billing](https://console.anthropic.com/settings/billing)**
2. Adicione crédito — **mínimo US$ 5** (pagamento único, não é assinatura).

> Sem crédito, a Alexa responde com erro mesmo que todo o resto esteja certo.
> 💚 A boa notícia: o uso em casa custa **centavos por mês**.

---

## 🚀 O passo a passo (7 etapas)

> Lembre: você pode pedir pro Claude fazer cada uma destas etapas por você.

1. **Coloque crédito e crie sua chave do Claude** — em [console.anthropic.com/settings/billing](https://console.anthropic.com/settings/billing) (crédito) e [/settings/keys](https://console.anthropic.com/settings/keys) (criar a chave). Guarde a chave num lugar seguro — o Claude te ajuda a salvá-la protegida no seu Mac.

2. **Instale as ferramentas** — peça: *"instale as ferramentas necessárias pra este projeto"*. São 3 (Go, AWS CLI e SAM CLI) e existem uns detalhes chatos de instalação no Mac que o Claude já conhece.

3. **Conecte a sua conta AWS** — o Claude roda `aws configure` com você e usa a região `us-east-1`.

4. **Suba o "cérebro" na nuvem (deploy)** — peça: *"faça o deploy do backend"*. É praticamente um comando; o Claude cuida do resto.

5. **Crie a Skill da Alexa** — no **[Alexa Developer Console](https://developer.amazon.com/alexa/console/ask)**:
   - **Create Skill** → modelo **Custom** → **Provision your own**
   - Idioma: **Português (Brasil)**
   - Nome de invocação: **me responda**
   - Importe o arquivo [`skill-pt-BR.json`](skill-pt-BR.json) (aba *Interaction Model → JSON Editor*) — ele já vem pronto — e clique em **Build Model**.

6. **Ligue a Skill ao backend** — cole o endereço do backend (o Claude te mostra qual é) no campo *Endpoint* da Skill e autorize a conexão. O Claude roda o comando de autorização.

7. **Teste** 🎉 — com o dispositivo em Português (Brasil), diga:
   > **"Alexa, abre o me responda"** → e faça a sua pergunta.

---

## 🗣️ Como usar no dia a dia

- **"Alexa, abre o me responda"** → depois pergunte o que quiser.
- Ou direto: **"Alexa, pergunta pro me responda o que é blockchain"**.

> As skills da Alexa **sempre** exigem uma palavra de invocação ("me responda"). Não dá pra falar direto com o Claude sem ela — é uma limitação da própria Alexa.

---

## 💰 Custos

- **Claude (Anthropic):** pago por uso. Com o modelo padrão (Haiku 4.5), uso doméstico = **centavos por mês**. Exige o crédito mínimo de US$ 5.
- **AWS:** o plano gratuito cobre tranquilamente o uso pessoal.

---

## 🧠 Detalhes técnicos e "pegadinhas" (pro Claude, não pra você)

Todos os comandos exatos, a arquitetura e as **armadilhas de configuração** estão no arquivo **[`CLAUDE.md`](CLAUDE.md)**. Ele é lido **automaticamente pelo Claude Code** — então, na prática, você não precisa saber nada disso: o Claude já sabe. Está tudo lá caso queira espiar.

## 📚 Referência técnica completa

O projeto original suporta muito mais (vários provedores de IA, geração de imagem, jogos). A documentação técnica completa em inglês está em **[README.upstream.md](README.upstream.md)** e no repositório original: [jackmcguire1/alexa-chatgpt](https://github.com/jackmcguire1/alexa-chatgpt).

## ✍️ Créditos e autoria

- **Adaptação para Claude e manual:** [Ana G. Soares](https://instagram.com/ana.gsoares) — [UNIAGIL](https://uniagil.com), escola de gestão de projetos ágeis.
- **Projeto original:** [jackmcguire1/alexa-chatgpt](https://github.com/jackmcguire1/alexa-chatgpt), de [jackmcguire1](https://github.com/jackmcguire1).

## Licença

MIT — veja [LICENSE.md](LICENSE.md). Distribuído sob a mesma licença do projeto original.
