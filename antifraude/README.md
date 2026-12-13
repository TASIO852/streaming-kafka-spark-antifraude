# Detecção de Fraude em Cartão de Crédito em Tempo Real

> Parte do [streaming-kafka-spark-antifraude](../README.md). Caso de uso de antifraude.

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Detecção de fraude em cartão de crédito em tempo real com Spark, Kafka e Cassandra. |
| **Tipo** | Material de curso |
| **Tecnologias** | Scala, Spark 2.2, Kafka, Cassandra, Maven, Airflow |
| **Período** | 01/2023 a 10/2023 |
| **Como rodar** | `mvn package` e os scripts de `scripts/spark-jobs/` (projeto de 2018, nunca compilado nesta cópia). |
| **Créditos** | Baseado em curso da DataMantra. |
| **Decisão (revisão 2026)** | Reescrever como *Antifraude em tempo real* (fase 7). |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Estrutura

```text
Deteccao-de-fraude/
├── pom.xml                 # build Maven (Scala 2.11, Spark 2.2)
├── src/main/
│   ├── scala/              # jobs: treino do modelo, importação para o Cassandra e detecção em tempo real
│   └── resources/          # configurações (spark, cassandra) e dados de exemplo
├── scripts/
│   ├── deploy/             # deployInLocal.sh e deployToAWS.sh
│   └── spark-jobs/         # spark-submit de cada job (treino, importação, DStream e Structured Streaming)
├── dags/
│   └── frauddetection.py   # DAG do Airflow que encadeia os jobs
├── doc/
└── README.md
```

## Como rodar

```bash
mvn package
sh scripts/spark-jobs/sparkFraudDetectionTraining.sh
```

Projeto de curso de 2018: as versões de Spark e Scala precisam de um ambiente da época.
<!-- estrutura:fim -->

---

## Descrição

Este projeto visa identificar transações fraudulentas em cartões de crédito em tempo real, aprendendo e analisando os hábitos de gastos anteriores dos titulares de cartões. Ao detectar desvios desses hábitos, a plataforma sinaliza possíveis atividades fraudulentas, permitindo uma intervenção rápida e eficaz.

## Como Funciona

1. **Análise de Hábitos de Gastos:** Com base no histórico de transações, o sistema aprende padrões como valor, comerciantes frequentes, frequência de compras e tipo de produtos adquiridos.
2. **Verificação em Tempo Real:** Cada nova transação é comparada com o comportamento de gasto anteriormente aprendido.
3. **Detecção e Alerta:** Se uma transação desvia significativamente dos padrões aprendidos, ela é classificada como potencialmente fraudulenta e um alerta é gerado no painel.

## Escalabilidade

O sistema é projetado para processar milhões de transações. Para isso, utilizamos estruturas distribuídas que garantem uma análise eficiente e escalabilidade à medida que o volume de transações cresce.

## Tecnologias Utilizadas

- **Spark 2.2:** Para processamento distribuído de dados.
- **Kafka:** Para streaming de dados em tempo real.
- **Cassandra:** Como solução de armazenamento distribuído.
- **Airflow:** Para automação de jobs do Spark.
