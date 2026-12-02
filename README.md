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
