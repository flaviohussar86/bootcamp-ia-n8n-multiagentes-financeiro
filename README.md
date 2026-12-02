# bootcamp-ia-n8n-multiagentes-financeiro
Automação Multi-Agentes (Router + Pipeline) desenvolvida no n8n com Gemini para atendimento ao cliente e suporte financeiro.

# 🤖 Expansão de Sistema Multi-Agentes com n8n e Google Gemini

Este repositório contém a implementação e documentação da expansão de um fluxo **Multi-Agentes** desenvolvido no **n8n**, utilizando o modelo **Google Gemini** para roteamento e atendimento especializado.

---

## 🛠️ Requisitos Implementados

1. **Nova Categoria no Agente de Triagem:** Adicionada a categoria `FINANCEIRO` para tratar solicitações de boletos, notas fiscais, comprovantes e reembolsos, além da categoria `OUTRO` para entradas fora do escopo.
2. **Atualização do Roteador (Switch):** Configurada a nova regra de roteamento para a intenção `FINANCEIRO` e a rota de *Fallback/Default* para tratar entradas imprevistas.
3. **Agente Especialista Financeiro:** Criado um novo nó `AI Agent` integrado ao `Google Gemini Chat Model`, com diretrizes específicas para atendimento financeiro, conectado ao pipeline de revisão.
4. **Pipeline Sequencial de Revisão:** A saída do Especialista Financeiro é direcionada ao **Agente Revisor de Qualidade** antes da entrega da resposta final.
5. **Tratamento de Entradas Fora do Escopo:** Implementado tratamento para mensagens não reconhecidas (`OUTRO`), respondendo com orientação amigável sem quebrar o fluxo.

---

## 📐 Arquitetura do Fluxo

```text
[ Chat Trigger ]
       │
       ▼
[ Agente de Triagem (Gemini 2.5 Flash - Temp 0.1) ]
       │
       ▼
[ Nó Switch ] ─── (TECNICO) ────► [ Agente Técnico ] ──────────┐
       │                                                      │
       ├─── (COMERCIAL) ──► [ Agente Comercial ] ──────┼──► [ Revisor de Qualidade ] ──► [ Resposta Final ]
       │                                                      │
       ├─── (FINANCEIRO) ─► [ Agente Financeiro ] ─────┘
       │
       └─── (FALLBACK/OUTRO) ──► [ Mensagem de Orientação ao Usuário ]

⚙️ Prompts Utilizados
1. Agente de Triagem (System Prompt)
"Você é um agente de triagem e roteamento de atendimento. Analise a mensagem do usuário e responda APENAS com uma das palavras-chave em maiúsculas:
TECNICO: para dúvidas sobre erros, bugs, APIs e integrações.
COMERCIAL: para dúvidas sobre planos, preços, vendas e contratos.
FINANCEIRO: para solicitações de segunda via de boleto, notas fiscais e reembolsos.
OUTRO: para saudações genéricas ou assuntos fora do escopo. REGRA: Não inclua pontuação ou texto adicional."

2. Agente Especialista Financeiro (System Prompt)
"Você é o Especialista Financeiro da empresa. Sua missão é atender solicitações sobre boletos, segunda via de cobrança, emissão de nota fiscal (NF) e procedimentos de reembolso. REGRAS: Responda de forma cortês e profissional. Para segunda via de boleto, solicite a confirmação dos dados cadastrais antes de prosseguir."
🧪 Validação dos Testes

Teste 1: Solicitação de Segunda Via de Boleto (Requisito 4)
Entrada do Usuário: "Olá, preciso urgente da segunda via do meu boleto que venceu ontem."
Resultado da Triagem: FINANCEIRO
Rota executada: Nó Switch ➔ Agente Financeiro ➔ Revisor de Qualidade.
Status: Aprovado (O agente solicitou os dados de confirmação em tom corporativo padronizado).

Teste 2: Entrada Imprevista / Fora do Escopo (Requisito 5)
Entrada do Usuário: "Qual é a receita de bolo de chocolate?"
Resultado da Triagem: OUTRO
Rota executada: Nó Switch (Fallback / Default).
Status: Aprovado (O fluxo retornou a mensagem de orientação informando as categorias atendidas).

Chat
https://tiagopaiva93.app.n8n.cloud/webhook/37407d04-00aa-4dc8-bd6b-2167ef0e14fb/chat
