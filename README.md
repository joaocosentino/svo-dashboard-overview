# SVO Dashboard — Overview (Public)

> **Código privado**. Este repositório publica apenas visão geral e imagens **anonimizadas** do projeto.
> Para avaliação executiva/técnica, use este README e os screenshots abaixo. O código-fonte permanece privado por política corporativa.

## O que é
Plataforma de **analytics para Value Optimization** (VO) que padroniza KPIs e acelera decisões de savings por **fornecedor / região / metafunction**.
- KPIs centrais: **APV, NPP Target, Potential (%), Throughput (%), Total Savings**, tempo médio de implementação.
- **Drill-down** de ideias e **scorecards** automáticos.
- **Concentração de risco** por *expected savings* (áreas/componentes) e **aging** das ideias.
- Integração com **SharePoint – Global Workshop Manager** para workshops planejados vs. realizados e *inputs* de fornecedores (datas/itens críticos).
- **Supplier‑locked access** (HMAC), **snapshots Parquet** e **diffs mensais** para governança e rastreabilidade.

## Arquitetura (alto nível)
- **Frontend**: Dash/Plotly (UI responsiva com componentes padronizados).
- **Pipelines de dados**: ingestão semanal/mensal, *checksums*, diffs, Parquet snapshots.
- **KPIs**: padronizados e versionados (global/regional/supplier/metafunction).
- **Segurança**: acesso bloqueado por fornecedor (HMAC) + sanitização de dados nas exibições públicas.

## Screenshots
> Ilustrativos e anonimizados (valores meramente demonstrativos).
- **Global KPI Dashboard**  
  ![Global KPI](docs/img/global-kpi-overview.png)
- **Supplier Performance — per Region**  
  ![Performance per Region](docs/img/performance-per-region.png)

## Status & Acesso
Este repositório é **apenas overview**. O código do dashboard permanece **privado** no GitHub.
- Para discutir demonstrações ou solicitar informações adicionais, abra uma *issue* ou entre em contato.

## Contato
- GitHub: [@joaocosentino](https://github.com/joaocosentino)
- E‑mail: joao.cosentino@gmail.com

---
© 2025 — Conteúdo informativo. Sem licença de redistribuição do código.
