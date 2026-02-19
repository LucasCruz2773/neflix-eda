# Netflix EDA

Análise exploratória de dados (EDA) do **Netflix Daily Top 10** — ranking diário dos 10 títulos mais assistidos na Netflix.

## Sobre o projeto

O projeto explora o dataset `netflix_daily_top_10.csv`, que contém o top 10 diário de filmes e séries da Netflix. O notebook percorre desde a carga dos dados até a verificação de outliers, passando por checagem de tipos, intervalo temporal, tratamento de nulos e análise estatística.

## Dataset

- **Arquivo:** `datasets/netflix_daily_top_10.csv`
- **Período:** 01/04/2020 a 11/03/2022
- **Tamanho:** 7.100 linhas × 10 colunas

### Colunas

| Coluna                 | Descrição                                      |
|------------------------|------------------------------------------------|
| As of                  | Data de referência do ranking                  |
| Rank                   | Posição no top 10 (1 a 10)                     |
| Year to Date Rank      | Rank acumulado no ano                          |
| Last Week Rank         | Posição na semana anterior                     |
| Title                  | Nome do título                                 |
| Type                   | TV Show ou Movie                               |
| Netflix Exclusive      | Se é exclusivo Netflix (Yes/No)                |
| Netflix Release Date   | Data de lançamento na Netflix                  |
| Days In Top 10         | Quantidade de dias no top 10                   |
| Viewership Score       | Pontuação de audiência                         |

## Estrutura da análise (notebook)

1. **Criação do DataFrame** — Carregamento do CSV e visualização inicial.
2. **Verificando variáveis** — `info()`, tipos e conversão de `As of` para `datetime`.
3. **Intervalo de pesquisa** — Datas mínima e máxima do período coberto.
4. **Tamanho do DataFrame** — Número de linhas e colunas.
5. **Preenchendo dados nulos** — Identificação de nulos e preenchimento de `Netflix Exclusive` (NaN → `"No"`).
6. **Verificando Outliers** — Box plots (Viewership Score e Days In Top 10), estatísticas descritivas e detecção por método IQR, com amostras de registros extremos e conclusão sobre a natureza dos outliers.

## Requisitos

- Python 3.11
- pandas
- matplotlib (para os box plots)

## Como rodar

1. Clone o repositório e entre na pasta do projeto.
2. Crie e ative o ambiente (recomendado usar Pipenv):

   ```bash
   pipenv install
   pipenv shell
   ```

3. Instale o matplotlib se ainda não tiver:

   ```bash
   pip install matplotlib
   ```

4. Abra e execute o notebook:

   ```bash
   jupyter notebook netflix_eda.ipynb
   ```

   Ou use o Jupyter no VS Code/Cursor.

## Resumo dos achados (outliers)

- **Viewership Score:** Valores acima do limite IQR correspondem a títulos de audiência excepcional (ex.: Tiger King, Squid Game) — comportamento esperado em um ranking de top 10.
- **Days In Top 10:** Valores altos indicam títulos que ficaram muitas semanas no top 10; também são extremos esperados, não indicando erro de dados.
- **Rank:** Variável ordinal (1–10); detecção de outliers por IQR não se aplica.

## Licença

Uso educacional / projeto de estudo.
