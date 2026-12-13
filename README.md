# Streaming com Kafka e Spark: antifraude em tempo real

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Ambiente local de streaming com Kafka e Spark em Docker e um caso de uso completo de detecção de fraude em cartão de crédito em tempo real, com modelo treinado no Spark e resultados no Cassandra. |
| **Tipo** | Material de curso e laboratório |
| **Tecnologias** | Apache Kafka, Apache Spark (Structured Streaming e DStream), Scala, Python, Cassandra, Docker Compose, Airflow, Maven, sbt |
| **Como rodar** | Suba o ambiente com `docker compose up -d` em `ambiente-kafka-spark/` e siga o README de `antifraude/` para compilar e submeter os jobs. |
| **Segurança** | Variáveis do ambiente em `.env` local. Sem dados reais: as transações são de exemplo. |
| **Créditos** | `antifraude/`: curso de detecção de fraude da DataMantra (2018). `ambiente-kafka-spark/`: tutorial de Kafka-to-Spark com Docker. |
| **Decisão (revisão 2026)** | Unificado em dez/2026 a partir de Deteccao-de-fraude e Dados em streaming. Base do módulo de streaming (fase 7) do lakehouse-brasil-aberto. |
<!-- ficha-fase0:fim -->

As duas metades se completam: o ambiente fornece Kafka e Spark prontos, e o antifraude é o caso de negócio que justifica usar streaming.

## Como as partes se conectam

```mermaid
flowchart LR
  P[Produtor<br/>transações] -->|tópico Kafka| K[(Kafka)]
  K --> S[Spark Streaming<br/>job antifraude]
  M[Modelo treinado<br/>no Spark ML] --> S
  S -->|fraude ou não| C[(Cassandra)]
  A[Airflow] -. agenda treino e carga .-> M
```

| Peça | Onde está |
| --- | --- |
| Kafka, Spark, produtor e consumidor em Docker | `ambiente-kafka-spark/` |
| Treino do modelo, importação para o Cassandra e detecção em tempo real (DStream e Structured Streaming) | `antifraude/src/main/scala` |
| Scripts de `spark-submit` e deploy | `antifraude/scripts/` |
| DAG que encadeia os jobs | `antifraude/dags/frauddetection.py` |

## Estrutura

```text
streaming-kafka-spark-antifraude/
├── ambiente-kafka-spark/   # docker-compose, services/ (producer, consumer, spark-streaming), scripts/, doc/
├── antifraude/             # projeto Maven em Scala: src/, scripts/, dags/
├── doc/
├── .claude/
└── README.md
```

## Origem

| Pasta | Repositório de origem |
| --- | --- |
| `antifraude` | Deteccao-de-fraude |
| `ambiente-kafka-spark` | Dados em streaming |

## Próximos passos

Reescrever o antifraude com Kafka em modo KRaft e Spark 3 sobre o ambiente deste repositório, com o produtor gerando transações sintéticas. É o módulo de streaming previsto na fase 7 do [lakehouse-brasil-aberto](https://github.com/TASIO852/lakehouse-brasil-aberto).
