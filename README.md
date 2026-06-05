# ClearBank — Análise Financeira com Python

O notebook lê e valida um arquivo CSV de transações bancárias, agrupa os dados por mês, calcula métricas financeiras, sinaliza transações suspeitas e exporta o resultado em JSON.

## Descrição

A fintech fictícia **ClearBank** exporta mensalmente o histórico de transações dos clientes em um arquivo CSV que chega com problemas frequentes: campos vazios, valores inválidos, datas mal formatadas e tipos incorretos.

Este notebook resolve esse cenário em cinco etapas:

1. **Leitura** do arquivo `transacoes.csv` com o módulo nativo `csv`.
2. **Validação e limpeza**, descartando silenciosamente as linhas inválidas.
3. **Agrupamento mensal** com cálculo de métricas (crédito, débito, saldo, média, maior e menor valor).
4. **Identificação de transações suspeitas** (valor acima de R$ 10.000,00).
5. **Exportação** do relatório em `relatorio.json` e exibição formatada no terminal.


## Como executar
O notebook roda com **Python 3.10 ou superior**, tanto no Google Colab quanto no Jupyter Notebook local.

### Google Colab

1. Abra o arquivo `desafio-final.ipynb` no Google Colab.
2. Faça o upload do arquivo `transacoes.csv` para a sessão (ícone de pasta no painel esquerdo → botão de upload).
3. No menu, clique em **Ambiente de execução → Executar tudo** (ou rode cada célula em ordem, de cima para baixo).

## O que o notebook gera como saída
 
Ao executar todas as células, o notebook produz:
 
- **Resumo geral** no terminal — total de linhas lidas, válidas e inválidas.
- **Relatório mensal formatado** no terminal — para cada mês: quantidade de transações, total de crédito, total de débito, saldo, média, maior e menor valor, com valores em reais (padrão brasileiro: `R$ 1.234,56`).
- **Lista de transações suspeitas** no terminal — transações acima de R$ 10.000,00, com id, cliente, data e valor.
- **Arquivo `relatorio.json`** — o relatório completo em formato JSON, com a estrutura: dados de geração, período analisado, totais de transações válidas e inválidas, resumo mensal e lista de suspeitas.