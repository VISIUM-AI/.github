<div align="center">

# 👁️ VISIUM

**Decision Intelligence para vendedores de e-commerce.**
Transformar dados de marketplace em decisões — vendas, margem, anúncios e caixa.

</div>

---

> ### ↩️ Retomando o projeto (nova sessão ou conta)?
> **Leia primeiro:** **[`visium-brain/HANDOFF.md`](https://github.com/VISIUM-AI/visium-brain/blob/main/HANDOFF.md)** — o ponto de retomada com o estado de todo o ecossistema.

## Comece por aqui

Novo no ecossistema? Leia o **[visium-brain](https://github.com/VISIUM-AI/visium-brain)** —
a visão, as decisões (ADRs) e o conhecimento que orientam todo o resto. Para **retomar de onde
paramos**, o atalho é o **[HANDOFF](https://github.com/VISIUM-AI/visium-brain/blob/main/HANDOFF.md)**.

## O ecossistema

```mermaid
flowchart TD
    brain[visium-brain · cérebro]
    design[visium-design · design]
    core[visium-core · monorepo]
    saas[visium-saas · produto no ar]
    finance[finance-flow · caixa]

    brain -. orienta .-> core
    brain -. orienta .-> saas
    design --> core
    core --> saas
    saas -. receita → recebível .-> finance

    infra[visium-infra · devops]
    agents[visium-agents · agentes]
    prompts[visium-prompts · prompts]
```

## Repositórios

### 🚀 Produto
| Repo | O que é | Estado |
|------|---------|--------|
| **[visium-saas](https://github.com/VISIUM-AI/visium-saas)** | Cockpit de vendas do Mercado Livre + módulos (Perguntas, Anúncios/Sentinela) | Em produção |
| **[finance-flow](https://github.com/VISIUM-AI/finance-flow)** | SaaS de gestão de caixa e projeção para e-commerce | Fundação |

### 🧠 Conhecimento & Design
| Repo | O que é |
|------|---------|
| **[visium-brain](https://github.com/VISIUM-AI/visium-brain)** | Visão, decisões (ADRs) e conhecimento estratégico |
| **[visium-design](https://github.com/VISIUM-AI/visium-design)** | Linguagem visual: marca, tokens, componentes, UI/UX |

### 🏗️ Fundação de código
| Repo | O que é |
|------|---------|
| **[visium-core](https://github.com/VISIUM-AI/visium-core)** | Monorepo: apps, services, packages e shared |
| **[visium-infra](https://github.com/VISIUM-AI/visium-infra)** | Padrões de DevOps: deploy, CI/CD, monitoramento, backup, segurança |

### 🤖 IA & Automação
| Repo | O que é |
|------|---------|
| **[visium-agents](https://github.com/VISIUM-AI/visium-agents)** | Biblioteca de agentes (arquitetos, especialistas, product owner) |
| **[visium-prompts](https://github.com/VISIUM-AI/visium-prompts)** | Biblioteca oficial de prompts, por plataforma de IA |

## Princípios do ecossistema

- **A API oficial é a fonte de verdade** — nada de scraping ou número inventado.
- **Worker escreve, app lê** — a interface lê um snapshot pronto, nunca chama a API ao clicar.
- **Crescimento por módulos independentes**, com permissão por usuário.
- **Segurança por padrão** — RLS, segredos fora do cliente, tokens rotacionados.
- **Honestidade sobre precisão** — sinalizar incerteza em vez de fingir exatidão.

<div align="center">

---

*Decisões que travam um caminho viram ADR em [visium-brain](https://github.com/VISIUM-AI/visium-brain).*

</div>
