# FIAP · Tech Challenge Fase 1

Projeto em grupo da pós-graduação em Machine Learning. O objetivo é estimar a probabilidade de **churn** (cancelamento) de clientes e disponibilizar a predição por uma API. A Fase 1 vai do entendimento do problema à comparação de modelos, ao treinamento reproduzível e à demonstração da API.

## Primeira execução

Instale o Git e o **Python 3.11**. Clone o repositório e entre na pasta do projeto.

```bash
git clone https://github.com/rcicero/fiap_ml_fase1.git
cd fiap_ml_fase1
```

**Linux e macOS**

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab
```

**Windows (PowerShell)**

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

A base **Telco Customer Churn (IBM)** já vem no repositório, em `data/raw/telco_customer_churn.csv`, então os notebooks funcionam logo após a instalação. A [pasta de dados](data/) registra a origem, a versão, a licença e o alvo. O [dicionário de dados](docs/dicionario-de-dados.md) explica cada uma das 21 colunas.

## Como dividir a EDA entre cinco pessoas

Cada integrante pode fazer sua análise em um notebook próprio e trabalhar em uma branch independente.

1. No JupyterLab, duplique o [notebook-base de EDA](notebooks/eda/template.ipynb) na mesma pasta e renomeie a cópia para `<nome>-<tema>.ipynb`. Um exemplo é `ana-qualidade-dos-dados.ipynb`.
2. Use a mesma versão da base que o grupo escolheu. Registre a pergunta, as evidências, as limitações e as recomendações no seu notebook.
3. Abra um pull request com sua análise. Depois da revisão, consolidem os achados e as decisões de pré-processamento no [resumo da EDA](docs/eda-consolidada.md).

A [EDA geral](docs/eda-geral.md) já está disponível, com gráficos e recomendações, e pode servir de ponto de partida.

Uma divisão inicial possível é **qualidade dos dados**, **variáveis numéricas**, **variáveis categóricas**, **perfil do churn** e **vazamento de dados e features candidatas**. Usem os [combinados de contribuição](CONTRIBUTING.md) para organizar as branches e as revisões.

## Estrutura do repositório

| Pasta | O que vai nela |
| --- | --- |
| [`notebooks/eda/`](notebooks/eda/) | Notebook-base e análises individuais. |
| [`notebooks/modelagem/`](notebooks/modelagem/) | Experimentos e comparação entre Regressão Logística, Random Forest e MLP. |
| [`src/churn/`](src/churn/) | Código compartilhado de pré-processamento, treino, inferência e API. |
| [`tests/`](tests/) | Testes automatizados do pipeline e da API. |
| [`data/`](data/) | Base original em `raw/`, com registro de origem e licença. Saídas locais ficam em `processed/`. |
| [`artifacts/`](artifacts/) | Saídas locais do treinamento, como modelos serializados e métricas. |
| [`docs/`](docs/) | Backlog, [dicionário de dados](docs/dicionario-de-dados.md), [EDA geral](docs/eda-geral.md), síntese da EDA e documentação das entregas. |

## Imagem Docker

A imagem contém Python 3.11, as dependências de [`requirements-api.txt`](requirements-api.txt), o código de `src/` e o conteúdo de `artifacts/` no momento do build. O `requirements.txt` inclui esse mesmo arquivo e acrescenta as ferramentas de desenvolvimento.

```bash
docker build -t churn-api .
docker run --rm -p 8000:8000 churn-api
```

Por padrão, o container procura o objeto `app` em `src/churn/api.py`. **Ele só inicia depois que a API for implementada nesse caminho.** O healthcheck da imagem consulta `GET /health`.

| Opção do `docker run` | Para que serve |
| --- | --- |
| `-e APP_MODULE=pacote.modulo:app` | Servir outra aplicação ASGI de `src/`. |
| `-e PORT=9000 -p 9000:9000` | Mudar a porta. |
| `-v "$(pwd)/artifacts:/app/artifacts:ro"` | Usar outro modelo sem refazer a imagem. |

## Entregas da fase

O [mapa do backlog](docs/backlog.md) indica onde entram os dez épicos e o que cada um precisa entregar. Comecem pelo **ML Canvas, pela escolha da base e pela definição das métricas**. A EDA alimentará o pré-processamento, que será compartilhado entre os três experimentos de modelagem. O pipeline do modelo escolhido servirá à API FastAPI, com `GET /health` e `POST /predict`.

O treinamento, a API e os testes do pipeline serão implementados nos respectivos épicos. Quando estiverem disponíveis, registrem nesta página os comandos de treino, de execução local da API e dos testes.

A entrega inclui o Model Card e um **vídeo STAR de até cinco minutos** com a demonstração da API e os resultados. Docker, CI e documentação de arquitetura são melhorias P1. O deploy em nuvem é opcional (P2).
