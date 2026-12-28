# Projeto Atmos — Ingestão multi-cloud de dados climáticos

Pipeline de ingestão de dados meteorológicos construída com **Azure Data Factory**, integrando duas fontes em nuvens diferentes e gravando em uma **landing zone no ADLS Gen2** com particionamento estilo Hive.

- **API REST Visual Crossing** — clima diário e backfill histórico por período
- **Google BigQuery** — microdados históricos e tabela de estações do INMET (base pública [Base dos Dados](https://basedosdados.org/): `basedosdados.br_inmet_bdmep.microdados` e `basedosdados.br_inmet_bdmep.estacao`)

## Arquitetura

```
Visual Crossing API ──► Azure Data Factory ──► ADLS Gen2 (landing)
Google BigQuery     ──►  (pipelines            ├── visualcrossing/<cidade>/year=/month=/day=/
(INMET)                   parametrizadas)      ├── inmet/microdados/<estação>/ano=/
                                               └── inmet/estacao/
                               │
                          Azure Key Vault
                     (segredos via Managed Identity)
```

## Pipelines

| Pipeline | Fonte | O que faz | Parâmetros |
|---|---|---|---|
| `pl_ingest_visualcrossing_landing_dev_daily` | API Visual Crossing | Carga diária do clima da cidade, com trigger agendado às 07:00 (horário de Brasília) | `city` |
| `pl_ingest_visualcrossing_landing_dev_history` | API Visual Crossing | Backfill histórico: gera a lista de datas do período e itera com ForEach, uma chamada por dia | `city`, `startDate`, `endDate` |
| `pl_ingest_inmet_landing_dev` | Google BigQuery (INMET) | Microdados por estação meteorológica, um ano por iteração do ForEach (paralelo), com consulta dinâmica | `id_estacao`, `start_year`, `end_year` |
| `pl_ingest_inmet_estacao_landing_dev` | Google BigQuery (INMET) | Tabela de estações do INMET para a landing, em arquivo único `estacao.csv` | — |

## Como funciona

- **Parametrização:** cidade, datas, estação e anos são parâmetros de pipeline/dataset — a mesma pipeline serve para carga diária e histórico, sem duplicar código. Cidades com espaço e acento são tratadas com `encodeUriComponent`.
- **Landing zone:** arquivos JSON (Visual Crossing) e CSV (INMET) no ADLS Gen2, organizados com particionamento estilo Hive (`year=/month=/day=`, `ano=`), prontos para as camadas de transformação.
- **Idempotência:** o destino é determinístico por chave natural — partição e nome do arquivo derivam do dado (cidade + data no Visual Crossing; estação + ano nos microdados do INMET; nome fixo `estacao.csv` na tabela de estações), sem timestamp de execução. Reexecutar o backfill regrava exatamente o mesmo arquivo, sem duplicar dados na landing. Testado reexecutando o mesmo dia do histórico duas vezes: um único arquivo por partição. Deduplicação e merge ficam para a camada de transformação.
- **Segurança:** nenhuma credencial no código. A chave da API e a credencial do BigQuery ficam no **Azure Key Vault** e são acessadas em tempo de execução via **Managed Identity**.
- **Versionamento:** o Data Factory é integrado ao GitHub (branch de publicação `adf_publish`), com convenção de nomenclatura consistente (`ls_`, `ds_`, `pl_`, `tr_` + sufixo de ambiente).

## Estrutura do repositório

```
├── pipeline/        # Definições das pipelines do ADF
├── dataset/         # Datasets parametrizados (fonte e landing)
├── linkedService/   # Conexões: HTTP, BigQuery, ADLS Gen2, Key Vault
├── trigger/         # Trigger diário da carga Visual Crossing
└── README.md
```

## Tecnologias

Azure Data Factory · ADLS Gen2 · Azure Key Vault · Managed Identity · Google BigQuery · API REST · JSON · CSV · Git/GitHub

## Próximos passos

- Camadas de transformação (bronze/silver/gold) sobre a landing zone
- Modelagem analítica e dashboard de consumo
- Testes de qualidade de dados e monitoramento de execuções

## Autora

Carla Lerisse — engenheira mecânica em transição para engenharia de dados.

[LinkedIn](https://www.linkedin.com/in/carlalerisse) · [GitHub](https://github.com/carlalerisse)
