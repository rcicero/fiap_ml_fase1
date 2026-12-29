# Dados do projeto

- `raw/` guarda a cópia original da base, preservada como foi obtida.
- `processed/` guarda saídas locais que podem ser recriadas a partir da base original.

A base está versionada em [`raw/telco_customer_churn.csv`](raw/telco_customer_churn.csv), o caminho que o [notebook-base](../notebooks/eda/template.ipynb) espera. Basta clonar ou atualizar o repositório. Não edite esse arquivo: tratamentos devem ser feitos em código.

## Registro da base (EP02)

| Informação | Registro |
| --- | --- |
| Dataset | Telco Customer Churn (IBM). Dados de exemplo de uma empresa de telecomunicações fictícia. |
| Origem | Repositório [IBM/telco-customer-churn-on-icp4d](https://github.com/IBM/telco-customer-churn-on-icp4d). |
| URL de obtenção | [Telco-Customer-Churn.csv](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv) |
| Data de obtenção | 28/12/2026 |
| Conteúdo | 7.043 linhas (uma por cliente) e 21 colunas. |
| SHA-256 | `16320c9c1ec72448db59aa0a26a0b95401046bef5d02fd3aeb906448e3055e91` |
| Licença | Apache 2.0, conforme o repositório de origem, que não declara uma licença separada para os dados. [Cópia da licença](LICENSE-telco.txt). |
| Variável-alvo e classe positiva | `Churn`, com `Yes` (cancelou) como classe positiva. |
| Dicionário de dados | [`docs/dicionario-de-dados.md`](../docs/dicionario-de-dados.md) |

O arquivo foi apenas renomeado; o conteúdo é idêntico ao original.

**Atenção à versão.** A IBM também distribui uma edição ampliada, com colunas como `Churn Reason` e `Churn Score`. Ela não é a base deste projeto, e essas colunas causariam vazamento do alvo.

Os demais arquivos em `raw/` e tudo em `processed/` são ignorados pelo Git. Se a equipe gerar dados processados, registre o comando ou o notebook que os produz.
