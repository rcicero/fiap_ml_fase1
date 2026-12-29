# EDA geral: o que diferencia quem cancela?

Resultado do notebook [`rcicero-eda-geral.ipynb`](../notebooks/eda/rcicero-eda-geral.ipynb), com os gráficos e tabelas principais. A base é a **Telco Customer Churn (IBM)**, com 7.043 clientes e 21 colunas, registrada no [guia de dados](../data/README.md).

Esta é uma análise individual. As decisões do grupo ficam na [síntese da EDA](eda-consolidada.md).

## Em resumo

- **26,5% dos clientes cancelaram.** Prever sempre "não cancela" já acerta 73%, então acurácia sozinha engana.
- **O contrato é a variável categórica mais associada ao churn:** 43% no mensal, 11% no anual e 3% no de dois anos.
- **O maior risco está no contrato mensal com fibra:** 55% de churn em 2.128 clientes.
- **O tempo de casa pesa principalmente no contrato mensal.**
- **O efeito do preço se inverte** quando se compara dentro do mesmo serviço de internet (DSL ou fibra).

## 1. Qualidade dos dados

| Verificação | Resultado |
| --- | --- |
| Nulos detectados pelo pandas | 0 |
| `TotalCharges` em branco | 11 linhas, exatamente os clientes com `tenure = 0` |
| `customerID` repetido | 0 |
| Linhas repetidas sem contar o ID | 22, com IDs distintos |
| Outliers pelo critério do IQR | 0 nas três variáveis numéricas |

`TotalCharges` é lida como texto por causa dos espaços em branco. Esses clientes ainda não têm cobrança acumulada, então preencher com 0 tem significado. As 22 linhas repetidas são clientes diferentes de mesmo perfil e não devem ser removidas.

## 2. Variável-alvo

![Barras: 5.174 clientes não cancelaram (73,5%) e 1.869 cancelaram (26,5%)](img/eda-geral/alvo-balanceamento.png)

O desbalanceamento é moderado. Precision, recall, F1 e PR-AUC são mais informativas do que acurácia. Na PR-AUC, a referência de um modelo aleatório é cerca de 0,27.

## 3. Variáveis numéricas

![Distribuições de tempo de casa, cobrança mensal e cobrança total para quem cancelou e quem não cancelou](img/eda-geral/numericas-distribuicao.png)

| Mediana | Cancelou | Não cancelou |
| --- | ---: | ---: |
| Tempo de casa (meses) | 10 | 38 |
| Cobrança mensal (US$) | 79,65 | 64,43 |
| Cobrança total (US$) | 703,55 | 1.679,53 |

A cobrança total menor entre quem cancelou reflete o pouco tempo de casa.

![Taxa de churn por tempo de casa: 53% até 6 meses, 36% de 7 a 12, 29% de 13 a 24, 20% de 25 a 48 e 10% de 49 a 72](img/eda-geral/tenure-faixas.png)

## 4. Variáveis categóricas

O V de Cramér mede a força da associação com o churn, de 0 (nenhuma) a 1 (total). Ele avalia uma variável por vez e serve para orientar a investigação, não para selecionar features.

![V de Cramér por variável: Contract lidera com 0,41, seguida de OnlineSecurity com 0,35 e TechSupport com 0,34; gender e PhoneService têm 0,01](img/eda-geral/cramer.png)

![Taxa de churn por categoria de contrato, internet, pagamento, segurança online, suporte técnico e idoso](img/eda-geral/categoricas-taxa.png)

- **Internet:** a fibra tem 42% de churn, contra 19% no DSL e 7% entre quem não tem internet.
- **Pagamento:** *electronic check* tem 45%; as demais formas ficam entre 15% e 19%.
- **Segurança online e suporte técnico:** quem tem internet sem esses serviços cancela quase três vezes mais do que quem os contratou.

## 5. Cruzamentos

![Taxas de churn de contrato por serviço de internet e de contrato por tempo de casa](img/eda-geral/contrato-cruzamentos.png)

- **Contrato e fibra têm sinais próprios.** A fibra tem o maior churn em todos os contratos, e o contrato mensal tem o maior churn em todos os serviços de internet.
- **Tempo de casa e contrato interagem.** No contrato mensal, o churn cai de 55% para 26% entre a primeira e a última faixa. No anual, fica entre 8% e 13%, sem queda. Células com menos de 100 clientes pedem cautela.

O preço também muda de sentido. No geral, quem cancela paga mais, mas isso reflete em boa parte a fibra, que é mais cara e tem mais churn:

| Cobrança mensal mediana (US$) | Cancelou | Não cancelou |
| --- | ---: | ---: |
| DSL | 49,25 | 59,75 |
| Fibra | 87,55 | 94,80 |
| Sem internet | 20,00 | 20,15 |

## 6. Vazamento e redundância

- `TotalCharges` é quase igual a `tenure × MonthlyCharges` (correlação acima de 0,999).
- "No internet service" se repete em seis colunas, e "No phone service" repete `PhoneService = No`. Com one-hot encoding, geram colunas idênticas.
- Nenhuma coluna registra algo que claramente só exista depois do cancelamento. A base, porém, não informa quando cada atributo foi medido.

## 7. Recomendações para o pipeline

São hipóteses a confirmar por validação cruzada nos dados de treino.

| Campo | Tratamento sugerido | Motivo |
| --- | --- | --- |
| `customerID` | Excluir | Identificador |
| `TotalCharges` | Converter, preencher com 0 quando `tenure = 0` e testar o modelo sem ela | Redundante |
| `tenure`, `MonthlyCharges` | Padronizar para Regressão Logística e MLP | Escalas diferentes |
| Serviços com "No internet/phone service" | Unir a "No" e manter `InternetService` e `PhoneService` | Evita colunas idênticas |
| Demais categóricas | One-hot encoding com `handle_unknown="ignore"` | Poucas categorias |
| `Contract` × `tenure` | Testar a interação na Regressão Logística | O efeito do tempo muda com o contrato |
| `gender`, `PhoneService` | Manter no início e testar a remoção | Associação quase nula isoladamente |
| `Churn` | Yes = 1, divisão estratificada e teste de `class_weight` | Desbalanceamento |

## Limitações

- As associações são descritivas e **não provam causa**. Migrar um cliente para contrato anual não garante que ele fique.
- A análise usa a base inteira, sem separar treino e teste.
- A base é um retrato único, sem datas, e não permite avaliar sazonalidade nem mudanças no tempo.

## Como atualizar

Os gráficos são cópias das saídas do notebook. Se a análise mudar, execute o notebook de novo e substitua as imagens em `docs/img/eda-geral/` e os números desta página.
