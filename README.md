# pcdf-bo-triagem

Projeto-guia da disciplina MLOps & CI/CD (MBA em BI & Data Science). Construído ao vivo, aula a aula, pelo professor como demonstração prática de um pipeline de MLOps completo — do provisionamento de infraestrutura ao monitoramento em produção.

## Objetivo
Classificar e priorizar automaticamente Boletins de Ocorrência (BO): a partir do relato textual registrado pelo comunicante, o modelo sugere a natureza da ocorrência e um nível de urgência, apoiando o encaminhamento mais rápido à unidade responsável.

O modelo não substitui a decisão humana do delegado/atendente — apenas prioriza a fila de trabalho.

## Roadmap do curso (o que é construído em cada aula)

* **Aula 1:** Setup do ambiente, estrutura de pastas, dataset sintético, README
* **Aula 2:** `terraform/` — infraestrutura Azure (Storage Account) via Terraform
* **Aula 3:** `pulumi/` — mesma infraestrutura recriada em Pulumi (Python)
* **Aula 4:** `airflow/dags/` — DAG de ingestão e limpeza dos BOs
* **Aula 5:** `kubeflow/` — pipeline de treino e avaliação do classificador
* **Aula 6:** `.github/workflows/` — pipeline de CI/CD (lint, testes, build, deploy)
* **Aula 7:** `app/`, `k8s/` — API de classificação containerizada, deploy no AKS via Helm, monitoramento (Prometheus/Grafana)
* **Aula 8:** Apresentação final — pipeline completo em produção

## Estrutura do repositório

pcdf-bo-triagem/
├── data/                 # dataset sintético dos BOs
├── terraform/            # IaC declarativa (Aula 2)
├── pulumi/               # IaC imperativa em Python (Aula 3)
├── airflow/dags/         # orquestração de dados (Aula 4)
├── kubeflow/             # pipeline de treino de ML (Aula 5)
├── app/                  # código da API + testes (Aulas 6-7)
├── k8s/                  # Helm chart de deploy (Aula 7)
└── .github/workflows/    # pipeline de CI/CD (Aula 6)