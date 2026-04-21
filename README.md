# 💸 Invoice Reminder Bot

> Régua de cobrança automática por WhatsApp e email — elimina inadimplência e cobrança manual em PMEs.

---

## 🔴 Problema

Cobrança manual é um dos maiores gargalos de pequenas empresas:

- Responsável esquece de cobrar no prazo certo
- Constrangimento ao abordar clientes inadimplentes
- Sem registro de quem pagou, quem prometeu e quem ignorou
- Caixa prejudicado por atrasos evitáveis

---

## ✅ Solução

Fluxo automatizado de cobrança com:

1. **Lembrete pré-vencimento** (3 dias antes) — tom amigável
2. **Aviso no dia do vencimento** — com link de pagamento
3. **Cobrança pós-vencimento** (1, 3 e 7 dias) — tom progressivo
4. **Alerta interno** para o time quando cliente não responde
5. **Registro automático** de status em planilha

---

## 📊 Resultado esperado

- Redução significativa de inadimplência
- Zero cobrança feita manualmente
- Histórico completo por cliente
- Mais tempo livre para o time focar em vendas

---

## 🛠️ Stack

- **n8n** — orquestração e agendamento
- **Python** — lógica de regras e status
- **Google Sheets API** — base de clientes e status
- **WhatsApp API / Evolution API** — envio de mensagens
- **SMTP / SendGrid** — envio de emails
- **Docker** — ambiente de execução

---

## 📁 Estrutura do projeto

```
invoice-reminder-bot/
├── README.md
├── workflows/          # Fluxos n8n exportados (.json)
├── scripts/            # Scripts Python
├── templates/          # Templates de mensagem WhatsApp e email
├── sample-data/        # Planilha de exemplo
├── assets/             # Diagramas e prints
└── docs/               # Documentação
```

---

## 🚀 Como usar

```bash
git clone https://github.com/LeoDev91/invoice-reminder-bot

# Importe o workflow no n8n
# Arquivo: workflows/invoice-reminder-flow.json

# Configure variáveis
cp .env.example .env
```

> **Pré-requisitos:** n8n, WhatsApp API ativa, Google Sheets com lista de clientes.

---

## 💼 Aplicação comercial

Ideal para **escolas livres, contabilidades, clínicas, serviços recorrentes e qualquer PME com cobrança mensal**.

**Quer uma versão personalizada para seu negócio?**

- ✉️ lbcofre91@gmail.com
- 💬 [WhatsApp](https://wa.me/5541992247130)
- 🔗 [LinkedIn](https://www.linkedin.com/in/leonardocofre)

---

## 📄 Licença

MIT License
