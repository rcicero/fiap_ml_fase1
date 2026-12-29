# Dicionário de dados

Colunas da base **Telco Customer Churn (IBM)**, registrada no [guia de dados](../data/README.md). São 7.043 linhas e 21 colunas, e cada linha é um cliente.

As contagens e os valores foram calculados no arquivo do projeto. Não encontramos um dicionário oficial completo para esta versão: as descrições são uma interpretação dos nomes e valores das colunas e devem ser revisadas pelo grupo. A exceção é `Churn`, definida na [documentação da IBM](https://www.ibm.com/docs/SSEP7J_11.1.0/com.ibm.swg.ba.cognos.ig_smples.doc/c_telco_dm_sam.html).

## Identificação e alvo

| Coluna | Significado | Tipo | Valores |
| --- | --- | --- | --- |
| `customerID` | Código do cliente. Não deve entrar no modelo. | Texto | Único por linha, no formato `0000-AAAAA` |
| `Churn` | **Variável-alvo.** Se o cliente saiu no último mês. `Yes` é a classe positiva. | Categórica | `No` 73,5% · `Yes` 26,5% |

## Perfil do cliente

| Coluna | Significado | Tipo | Valores |
| --- | --- | --- | --- |
| `gender` | Gênero registrado | Categórica | `Male` 50,5% · `Female` 49,5% |
| `SeniorCitizen` | Se é uma pessoa idosa. A base não informa a idade de corte. | Binária (0/1) | `0` não 83,8% · `1` sim 16,2% |
| `Partner` | Se tem cônjuge ou parceiro(a) | Categórica | `No` 51,7% · `Yes` 48,3% |
| `Dependents` | Se tem dependentes | Categórica | `No` 70,0% · `Yes` 30,0% |

## Serviços contratados

| Coluna | Significado | Tipo | Valores |
| --- | --- | --- | --- |
| `PhoneService` | Serviço de telefone | Categórica | `Yes` 90,3% · `No` 9,7% |
| `MultipleLines` | Mais de uma linha telefônica | Categórica | `No` 48,1% · `Yes` 42,2% · `No phone service` 9,7% |
| `InternetService` | Tipo de internet. `No` indica que não tem o serviço. | Categórica | `Fiber optic` 44,0% · `DSL` 34,4% · `No` 21,7% |
| `OnlineSecurity` | Segurança online | Categórica | `No` 49,7% · `Yes` 28,7% · `No internet service` 21,7% |
| `OnlineBackup` | Backup online | Categórica | `No` 43,8% · `Yes` 34,5% · `No internet service` 21,7% |
| `DeviceProtection` | Proteção de equipamentos | Categórica | `No` 43,9% · `Yes` 34,4% · `No internet service` 21,7% |
| `TechSupport` | Suporte técnico | Categórica | `No` 49,3% · `Yes` 29,0% · `No internet service` 21,7% |
| `StreamingTV` | Streaming de TV | Categórica | `No` 39,9% · `Yes` 38,4% · `No internet service` 21,7% |
| `StreamingMovies` | Streaming de filmes | Categórica | `No` 39,5% · `Yes` 38,8% · `No internet service` 21,7% |

## Contrato e cobrança

| Coluna | Significado | Tipo | Valores |
| --- | --- | --- | --- |
| `tenure` | Tempo como cliente, em meses | Numérica (inteiro) | 0 a 72 · mediana 29 |
| `Contract` | Tipo de contrato: mensal, de um ano ou de dois anos | Categórica | `Month-to-month` 55,0% · `Two year` 24,1% · `One year` 20,9% |
| `PaperlessBilling` | Fatura digital, sem papel | Categórica | `Yes` 59,2% · `No` 40,8% |
| `PaymentMethod` | Forma de pagamento: cheque eletrônico, cheque pelo correio, transferência automática ou cartão de crédito automático | Categórica | `Electronic check` 33,6% · `Mailed check` 22,9% · `Bank transfer (automatic)` 21,9% · `Credit card (automatic)` 21,6% |
| `MonthlyCharges` | Valor cobrado por mês | Numérica (decimal) | 18,25 a 118,75 · mediana 70,35 |
| `TotalCharges` | Valor total cobrado desde o início | Numérica (decimal), **lida como texto** | 18,80 a 8.684,80 · mediana 1.397,48 · 11 em branco |

A base não informa a moeda. Nas análises, assumimos dólar (US$). As porcentagens podem não somar 100% por arredondamento.

## Cuidados ao usar

- **`TotalCharges`** tem 11 linhas com um espaço em branco, todas com `tenure = 0`. O pandas não as conta como nulas. Converta para número e preencha com 0.
- **`SeniorCitizen`** usa `0`/`1`, enquanto as demais colunas de sim ou não usam `No`/`Yes`. O contrato de entrada da API precisa respeitar essa diferença.
- **`No internet service` e `No phone service`** repetem a informação de `InternetService = No` e `PhoneService = No`.

A [EDA geral](eda-geral.md) mostra a relação de cada variável com o churn.
