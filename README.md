# Agente de Inteligência de Mercado


![Fluxo do dado à decisão com agentes](imagem-fluxo.png)

Arquitetura de agentes conversacionais em Databricks que apoiam a rotina mensal de inteligência de mercado: validar fontes, detectar problemas e montar a pauta da reunião.

> Descrição de arquitetura e método. Nenhum dado interno, prompt proprietário ou resultado de empresa é exposto.

## Problema

A reunião mensal não pode nascer da leitura de um dashboard. Ela precisa de pauta: os principais problemas dos últimos 15 dias, com fonte validada e dono para cada decisão.

## Arquitetura proposta

| Agente | Missão |
|---|---|
| **Validador de fontes** | Confere fonte, período, cobertura e divergência antes de o número ir para a sala |
| **Importações** | Observa produtos, marcas e modelos novos chegando ao mercado |
| **Oportunidades** | Encontra modelos e categorias em ascensão nos marketplaces |
| **Radar social** | Busca sinais em redes sociais e tráfego que o dia a dia não mostra |

## Como funciona

1. **Coleta** — jobs agendados chamam fontes externas e salvam o bruto com governança
2. **Modelagem** — tabelas analíticas em SQL (Databricks/BigQuery), validadas e documentadas
3. **Agentes** — ferramentas de consulta sobre as tabelas, com regras de validação de fonte
4. **Pauta automática** — principais problemas do período viram agenda de 45 minutos, com decisões e responsáveis

## O que este projeto demonstra

Databricks SQL, Dashboards e Agentes · IA aplicada à análise · automação · governança de dados · desenho de rotina de inteligência de mercado
