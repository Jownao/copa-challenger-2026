# ⚽🏆 Copa Challenger — Comunidade Dados por Todos

> **Solução completa** para a Copa Challenger Kaggle | Copa do Mundo FIFA 2018 & 2022

[![Kaggle](https://img.shields.io/badge/Kaggle-Copa%20Challenger-blue?logo=kaggle)](https://www.kaggle.com/competitions/copa-challenger-dados-por-todos)
[![Dataset](https://img.shields.io/badge/Dataset-FIFA%20World%20Cup-green?logo=kaggle)](https://www.kaggle.com/datasets/piterfm/fifa-football-world-cup)
[![Python](https://img.shields.io/badge/Python-3.10+-yellow?logo=python)](https://python.org)

---

## 🎯 Objetivo do Projeto

Desenvolver uma solução de dados de ponta a ponta para analisar e prever resultados das **Copas do Mundo FIFA 2018 (Rússia) e 2022 (Catar)**, percorrendo todas as etapas de um projeto real de Data Science:

1. **SQL** — Extração e consultas analíticas
2. **EDA** — Análise exploratória e visualizações
3. **Dashboard** — Storytelling e comunicação de resultados
4. **IA/ML** — Modelo preditivo com explicabilidade

---

## 📂 Estrutura do Projeto

```
copa-challenger-2026/
├── data/                              # CSVs do Kaggle (não versionados)
│   ├── matches_1930_2022.csv
│   ├── world_cup.csv
│   └── fifa_ranking_2022-10-06.csv
│
├── notebooks/
│   └── copa_challenger_final.ipynb    # 📓 Notebook principal (Kaggle)
│
├── dashboard/
│   └── app.py                         # 📊 Dashboard Streamlit
│
├── outputs/
│   ├── submission.csv                 # 📤 Arquivo de submissão
│   └── figures/                       # 📈 Gráficos gerados
│
├── requirements.txt
└── README.md
```

---

## 🔍 Principais Descobertas

### 1. Estatísticas Gerais
| Métrica | Copa 2018 | Copa 2022 |
|---------|-----------|-----------|
| Total de Partidas | 64 | 64 |
| Total de Gols | ~169 | ~172 |
| Média Gols/Jogo | ~2.64 | ~2.69 |
| Maior Goleada | — | — |

### 2. Performance das Seleções
- 🇫🇷 **França** venceu a Copa 2018 com o maior número de gols marcados
- 🇦🇷 **Argentina** venceu a Copa 2022 após dramática final nos pênaltis contra a França
- 🇲🇦 **Marrocos** surpreendeu em 2022, sendo a primeira seleção africana a chegar às semifinais

### 3. Análise de xG (Expected Goals) — 2022
- **Mais eficientes** (gols > xG): Argentina, Marrocos, Japão
- **Menos eficientes** (gols < xG): Países Baixos, Espanha
- A Copa 2022 foi a primeira com dados de xG sistemáticos, permitindo análise de eficiência de finalização

### 4. Padrões Identificados via SQL
- **Home advantage** é limitado (~34% de vitórias para o time "mandante") em campo neutro
- Jogos eliminatórios têm menos gols que a fase de grupos (estratégia defensiva)
- A Final 2022 (Argentina 3×3 França) foi a mais emocionante das duas edições

---

## 🤖 Estratégia de Modelagem

### Abordagem
- **Problema**: Classificação multiclasse — Vitória Mandante / Empate / Vitória Visitante
- **Split temporal**: Treino em dados de 2018, teste em dados de 2022 (evita data leakage)
- **Dados de entrada**: Estatísticas históricas calculadas com janelas deslizantes de jogos anteriores

### Features Utilizadas
| Feature | Descrição |
|---------|-----------|
| `home_goals_avg` | Média de gols marcados (últimos 5 jogos) |
| `home_conceded_avg` | Média de gols sofridos (últimos 5 jogos) |
| `home_win_rate` | Taxa de vitórias históricas |
| `away_*` | Mesmas features para o visitante |
| `phase_enc` | Fase do torneio (encodada) |
| `attack_diff` | Diferença de poder ofensivo |
| `defense_diff` | Diferença de poder defensivo |
| `winrate_diff` | Diferença de taxa de vitória |

### Modelos Treinados
| Modelo | Accuracy (Copa 2022) |
|--------|---------------------|
| Logistic Regression | baseline |
| Random Forest | — |
| **XGBoost** | **melhor** |
| LightGBM | — |

### Explicabilidade (SHAP)
As features mais importantes identificadas via SHAP values:
1. **Taxa de vitória histórica** (win_rate_diff)
2. **Diferença de ataque** (attack_diff)
3. **Fase do torneio** (phase_enc)
4. **Média de gols marcados** (home/away_goals_avg)

---

## 📊 Dashboard Streamlit

O dashboard interativo pode ser executado localmente com:

```bash
streamlit run dashboard/app.py
```

**Features do Dashboard:**
- 🎛️ Filtro por Copa (2018 / 2022 / Ambas)
- 📈 KPIs automáticos (gols, partidas, aproveitamento)
- 📊 4 abas: Resultados, Times & Gols, Análise Avançada, Dados Brutos
- 🔬 Análise de xG interativa
- 🏆 Ranking completo das seleções
- 🔍 Busca por time nos dados brutos

---

## 🗄️ Missão 1: SQL Highlights

8 queries desenvolvidas com **DuckDB**, incluindo:

```sql
-- Aproveitamento por seleção
WITH resultados AS (
    SELECT home_team AS team,
           CASE WHEN home_score > away_score THEN 1 ELSE 0 END AS win,
           ...
    UNION ALL
    SELECT away_team AS team, ...
)
SELECT team, pontos, aproveitamento_pct
FROM resultados
ORDER BY pontos DESC
```

---

## 🚀 Como Reproduzir

### 1. Instalar dependências
```bash
pip install -r requirements.txt
```

### 2. Baixar dados
Acesse [Kaggle Dataset](https://www.kaggle.com/datasets/piterfm/fifa-football-world-cup) e extraia os CSVs na pasta `data/`

### 3. Executar notebook
```bash
jupyter notebook notebooks/copa_challenger_final.ipynb
```

### 4. Executar dashboard
```bash
streamlit run dashboard/app.py
```

---

## 📤 Arquivo de Submissão

O arquivo `outputs/submission.csv` contém as predições do melhor modelo para os 64 jogos da Copa 2022.

Formato:
| match_id | home_team | away_team | prediction_label | actual_result | correct |
|----------|-----------|-----------|-----------------|---------------|---------|

---

## 💡 Conclusões Finais

1. **SQL + DuckDB** provou ser uma combinação poderosa para análise exploratória inicial — zero configuração, SQL completo diretamente sobre DataFrames.

2. **xG é um preditor relevante** de performance das seleções — times que superam consistentemente seu xG tendem a avançar mais no torneio.

3. **Dados históricos (1930-2022) agregam valor** mesmo para prever Copas recentes — a forma histórica de uma seleção captura padrões culturais/táticos persistentes.

4. **XGBoost/LightGBM** superam abordagens lineares para prever resultados de futebol, especialmente com features de diferença entre times.

5. **SHAP** é essencial para comunicar o modelo para stakeholders não-técnicos — transforma uma caixa preta em insights acionáveis.

---

## 📚 Referências

- Dataset: [FIFA World Cup 1930-2022 (piterfm)](https://www.kaggle.com/datasets/piterfm/fifa-football-world-cup)
- Competição: [Copa Challenger — Dados por Todos](https://www.kaggle.com/competitions/copa-challenger-dados-por-todos)
- xG Concept: [StatsBomb — A Guide to xG](https://statsbomb.com/soccer-metrics/expected-goals-xg-explained/)

---

*Copa Challenger — Comunidade Dados por Todos | 2026*
*Desenvolvido com ❤️ e Python*
