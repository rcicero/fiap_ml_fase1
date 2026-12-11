# Mapa do backlog

Resumo do planejamento *Tech Challenge Fase 1 — Backlog de desenvolvimento*. Os papéis abaixo são frentes de trabalho do backlog e podem ser distribuídos entre os cinco integrantes.

| Épico | Frente principal | Onde trabalhar | Critério de aceite resumido |
| --- | --- | --- | --- |
| EP01 · Fundação | MLOps | [README](../README.md), [guia de contribuição](../CONTRIBUTING.md) e [dependências](../requirements.txt) | Cada integrante consegue clonar o repositório, instalar as dependências e abrir o ambiente. |
| EP02 · Negócio | Ciência de Dados | [`docs/`](./) e [`data/`](../data/) | ML Canvas, origem da base, variável-alvo, dicionário de dados e critérios de sucesso documentados e revisados pelo grupo. |
| EP03 · EDA | Ciência de Dados | [`notebooks/eda/`](../notebooks/eda/) e [síntese](eda-consolidada.md) | Análises executáveis com visualizações, conclusões e recomendações de tratamento. |
| EP04 · Pré-processamento | Engenharia de ML | [`src/churn/`](../src/churn/) | Pipeline reutilizável em treino e inferência, com divisão estratificada, seed registrada e transformações ajustadas somente nos dados de treino de cada partição. |
| EP05 · Modelagem | Ciência de Dados | [`notebooks/modelagem/`](../notebooks/modelagem/) | Regressão Logística, Random Forest e MLP comparadas no mesmo protocolo. Seleção e ajuste do limiar em validação, avaliação do campeão no teste reservado e justificativa da escolha. |
| EP06 · Treinamento | Engenharia de ML | [`src/churn/`](../src/churn/) e [`artifacts/`](../artifacts/) | Treinamento executável por script, pipeline serializado e inferência capaz de reproduzir as predições do notebook. |
| EP07 · API | Engenharia de ML | [`src/churn/`](../src/churn/) | FastAPI executável localmente, com contrato de entrada e resposta, Swagger, `GET /health` e `POST /predict` com classe e probabilidade de churn. |
| EP08 · Testes | MLOps com apoio de Engenharia de ML | [`tests/`](../tests/) | Pelo menos dois testes automatizados passam e o fluxo de treino e inferência funciona em instalação limpa. Cobertura e execução em CI são P1. |
| EP09 · Automação e infraestrutura | MLOps | Raiz do repositório e [`.github/`](../.github/) | CI, Docker e versionamento de artefatos são P1. Deploy em nuvem é P2, se aprovado pelo grupo. |
| EP10 · Documentação e entrega | Todos | [`docs/`](./) e [README](../README.md) | Model Card, README com comandos verificados e vídeo STAR de até cinco minutos com API e resultados. Arquitetura é P1. |

## Dependências entre as frentes

- A origem e a versão da base e a definição do alvo (EP02) dão aos cinco notebooks uma referência comum para a EDA (EP03).
- A síntese da EDA alimenta o pré-processamento (EP04). A equipe de modelagem combina a métrica principal e o protocolo de comparação com quem implementa o pipeline (EP05).
- O treinamento exporta o pipeline completo (EP06). A API usa o artefato e a equipe valida a consistência das predições com testes (EP07 e EP08).
- A documentação e o roteiro STAR podem começar em paralelo. Antes de enviar, o grupo confere a execução em ambiente limpo, o histórico de commits e o acesso ao vídeo (EP10).
