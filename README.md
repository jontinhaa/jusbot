# ⚖️ JusBot — Assistente de Direitos do Consumidor e Trabalhistas

Motor **RAG (Retrieval-Augmented Generation)** que responde dúvidas de direito do consumidor e do trabalho em linguagem acessível e gera peças jurídicas, sempre fundamentado na legislação e citando a base legal.

📚 **Trabalho de Conclusão de Curso** — Bacharelado em Engenharia de Software, Universidade do Estado do Pará (UEPA), Campus Paragominas. Defendido em 2026 e aprovado com nota máxima (10).

---

## O problema

Grande parte da população não conhece seus direitos básicos como consumidor ou trabalhador, e a linguagem jurídica é uma barreira real. Consultar um advogado para cada dúvida simples é caro e inacessível para muitos.

O JusBot entende perguntas em linguagem natural ("meu produto quebrou em 10 dias, tenho direito a troca?") e responde de forma clara, citando a lei que fundamenta a resposta. Quando a legislação da base não cobre a pergunta, ele se abstém em vez de inventar.

## O que o sistema faz

- **Consulta jurídica em chat**, com conversa de vários turnos.
- **Geração de três peças:** notificação extrajudicial, reclamação ao PROCON e petição inicial no Juizado Especial Cível (JEC).
- **Base legal própria:** 3.767 trechos de cinco leis (CDC, CLT, Lei do FGTS e as duas leis do 13º salário), baixadas do Planalto e processadas por um parser próprio.

## Arquitetura

```
Pergunta do usuário
        │
        ▼
Busca híbrida no PostgreSQL
  ├─ semântica: embeddings multilingual-e5-large no pgvector
  └─ lexical: trigramas com pg_trgm
        │
        ▼
Fusão das duas listas por RRF (Reciprocal Rank Fusion)
        │
        ▼
Reconstrução do contexto (trecho + dispositivo pai)
        │
        ▼
Geração com grounding no Claude, com política de abstenção
        │
        ▼
Resposta ou peça + base legal citada
```

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Backend / API | Python, FastAPI |
| Banco e busca | PostgreSQL 16, pgvector, pg_trgm |
| Recuperação | Busca híbrida semântica + lexical com fusão RRF |
| Embeddings | multilingual-e5-large |
| Modelo de linguagem | Claude (Anthropic) |
| Interface | HTML com templates servidos pelo FastAPI |
| Migrações | Alembic |
| Infraestrutura | Docker Compose, Poetry |

Decisões de arquitetura em `docs/architecture/` e notas de metodologia em `docs/tcc_notes.md`.

## Autoria

Projeto desenvolvido por **Jhonatan Almeida Alves** e **Diogo Caldeira**, como TCC do curso de Engenharia de Software (UEPA, Campus Paragominas).
