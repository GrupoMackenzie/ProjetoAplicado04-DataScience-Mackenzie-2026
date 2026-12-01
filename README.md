# Projeto Aplicado 04 - DataScience - Mackenzie/2026 📊

**Projeto concluído** ✅

![Banner Mackenzie](https://github.com/GrupoMackenzie/ProjetoAplicado04-DataScience-Mackenzie-2026/blob/main/docs/imagens/Banner%20PA04.png)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GrupoMackenzie/ProjetoAplicado04-DataScience-Mackenzie-2026/blob/main/Projeto_Aplicado_IV.ipynb)

---

## 📌 Descrição do Projeto

**FlightSeries** é um produto analítico e preditivo baseado em **séries temporais** e **Aprendizado de Máquina** que modela a evolução histórica e projeta a demanda da aviação civil brasileira, a partir dos dados estatísticos abertos da **ANAC (Agência Nacional de Aviação Civil)** entre janeiro de 2000 e agosto de 2026.

O projeto compara modelos estatísticos clássicos (**SARIMAX** e **AutoARIMA**) com algoritmos de Machine Learning (**XGBoost** e **Random Forest**) e um **Ensemble** entre eles, na previsão mensal de **passageiros pagos** em voos regulares.

Inspirado na relevância da disseminação técnica e da segurança de voo promovida por divulgadores da aviação nacional (com especial homenagem ao especialista Lito Sousa, do canal *Aviões e Músicas*), o projeto possui caráter extensionista e está alinhado aos **ODS 8 (Trabalho Decente e Crescimento Econômico)** e **ODS 11 (Cidades e Comunidades Sustentáveis)** da Agenda 2030 da ONU.

---

## 📖 Aplicando o Conhecimento

* **A melhor forma de colocar em prática o que está sendo estudado é exercitando!**
* Isto não é apenas uma simples lista de códigos: este repositório é uma linha do tempo e uma coleção de etapas que contam a história da construção de uma solução completa em Ciência de Dados aplicada a séries temporais.
* Todo o aprendizado desenvolvido durante o curso na Universidade Presbiteriana Mackenzie foi testado, documentado e implementado aqui pelo nosso grupo.

---

## 🏷️ Sobre o Desenvolvimento

O projeto foi dividido em 4 etapas principais:

| Etapa | Descrição |
| :---: | :--- |
| **1** | Definição da equipe, proposta do projeto, fundamentação teórica inicial, especificação das variáveis da ANAC e estruturação do repositório. |
| **2** | Referencial teórico detalhado, desenho do pipeline da solução analítica e cronograma detalhado de atividades. |
| **3** | Ingestão e limpeza dos microdados, análise exploratória (EDA), tratamento de inconsistências históricas e implementação do modelo base (*baseline*). |
| **4** | Refinamento dos modelos preditivos (Machine Learning), avaliação comparativa de métricas, relatório técnico final e gravação do vídeo de apresentação. |

---

## 👥 Membros do Grupo

- ALBERTO NAGEM
- ANA JULIA DE ALMEIDA SAMPAIO
- DIOGO LIMA PEREIRA
- GABRIEL TORRES MENDES

---

## 🔬 Metodologia

```
Dados ANAC (2000–2026)
   └─► 1. Ingestão ............ leitura automatizada do arquivo compactado (1,1 mi registros)
   └─► 2. Pré-processamento ... correção de tipos, filtro de voos regulares, agregação mensal
   └─► 3. EDA e diagnóstico ... decomposição, testes ADF/KPSS, ACF/PACF, tratamento da COVID-19
   └─► 4. Modelagem ........... Naive Sazonal, SARIMAX, AutoARIMA, XGBoost, Random Forest, Ensemble
   └─► 5. Validação ........... backtesting (4 janelas) + teste final isolado (18 meses)
```

**Destaques técnicos:**

- **AutoARIMA** (`pmdarima`) para busca automática dos hiperparâmetros por AIC.
- **Previsão recursiva** nos modelos de ML: cada mês previsto alimenta os lags do mês seguinte, garantindo comparação justa com os modelos estatísticos e evitando *data leakage*.
- **Validação dupla sem sobreposição:** backtesting com janela expansível (mar/2023–fev/2025) e teste final isolado (mar/2025–ago/2026).
- **Tratamento da COVID-19** com variável *dummy* exógena (mar/2020–dez/2021).
- Métricas: **MAE**, **RMSE** e **MAPE**.

---

## 📈 Principais Resultados

| Modelo | MAPE Backtesting | MAPE Teste Final (18 meses) |
| :--- | :---: | :---: |
| XGBoost | **3,55%** | 11,94% |
| Random Forest | 3,65% | 9,83% |
| Ensemble (AutoARIMA + XGBoost) | 5,24% | 8,20% |
| Naive Sazonal | 7,91% | 8,28% |
| AutoARIMA (3,1,2)(1,0,1,12) | 8,74% | **4,49%** |
| SARIMAX (1,1,1)(1,1,1,12) | 8,89% | 6,07% |

- **Não há um modelo universalmente superior:** o desempenho depende do regime da série.
- Na **recuperação pós-COVID (2023–2024)**, os modelos de ML se adaptaram melhor ao novo nível da demanda.
- No **período estável (2025–2026)**, o **AutoARIMA** foi o melhor modelo (MAPE de 4,49%), com erro 26% menor que o SARIMAX manual.
- Os modelos de árvore não extrapolam além do máximo visto no treino e subestimaram a demanda nos meses de recorde.
- O **Ensemble** teve o menor pior caso entre os dois cenários, sendo a opção mais robusta em contextos de incerteza.

> A análise completa, incluindo limitações e melhorias futuras, está nas seções 8 e 9 do notebook.

---

## 📁 Estrutura do Repositório

```
ProjetoAplicado04-DataScience-Mackenzie-2026/
├── Projeto_Aplicado_IV.ipynb     # Notebook final: texto do projeto + código (100% executável)
├── README.md                     # Este arquivo
├── src/
│   └── Dados_Estatisticos.zip    # Base de dados da ANAC utilizada no projeto
└── docs/
    ├── PA04_A1.pdf               # Documento da Entrega 1
    └── imagens/                  # Imagens utilizadas no projeto e no README
```

---

## 🔗 Links do Projeto

- 📓 **Notebook (Colab):** [Projeto_Aplicado_IV.ipynb](https://colab.research.google.com/github/GrupoMackenzie/ProjetoAplicado04-DataScience-Mackenzie-2026/blob/main/Projeto_Aplicado_IV.ipynb)
- 🎥 **Vídeo de apresentação (YouTube):** [Projeto Aplicado IV - FlightSeries](https://youtu.be/n2XeGpXNEJw).
- 📊 **Slides da apresentação:** [PDF](https://github.com/GrupoMackenzie/ProjetoAplicado04-DataScience-Mackenzie-2026/blob/main/docs/FlightSeries%20%E2%80%93%20Apresenta%C3%A7%C3%A3o%20Final.pdf).
- 📄 [Documento Entrega Final](docs/PA04_A4.pdf)
- 🗂️ **Fonte dos dados:** [ANAC — Demanda e Oferta do Transporte Aéreo (descrição das variáveis)](https://www.gov.br/anac/pt-br/assuntos/dados-e-estatisticas/mercado-do-transporte-aereo/demanda-e-oferta/descricao-das-variaveis)

---

## 🚀 Como Usar

**Opção 1 — Google Colab (recomendado):** clique no botão **"Open in Colab"** no topo desta página e execute `Runtime → Run all`. As dependências são instaladas automaticamente na primeira célula e os dados são lidos diretamente deste repositório.

**Opção 2 — Ambiente local:**

1. Clonar este repositório:
   ```bash
   git clone https://github.com/GrupoMackenzie/ProjetoAplicado04-DataScience-Mackenzie-2026.git
   cd ProjetoAplicado04-DataScience-Mackenzie-2026
   ```
2. Instalar as dependências (Python 3.10+):
   ```bash
   pip install pandas numpy matplotlib statsmodels scikit-learn pmdarima xgboost jupyter
   ```
3. Abrir e executar o notebook:
   ```bash
   jupyter notebook Projeto_Aplicado_IV.ipynb
   ```

> ⏱️ A execução completa leva cerca de 3 a 4 minutos; o AutoARIMA e o backtesting são as etapas mais demoradas.

---

## 🛤 Roadmap do Projeto

Este roadmap apresenta as principais fases do projeto e seus marcos importantes.

### 📌 Etapas do Projeto

1️⃣ **Etapa 1: Definição e Proposta do Projeto** 📝 (Entrega: 31/08 | Checkpoint: 17/08)
   - [x] Definição do grupo e orientador
   - [x] Escolha do tema (Séries Temporais na Aviação Civil - ANAC)
   - [x] Alinhamento com os ODS 8 e 11 e caráter extensionista
   - [x] Descrição detalhada da base de dados e variáveis
   - [x] Elaboração do documento formal e configuração do repositório GitHub

2️⃣ **Etapa 2: Referencial Teórico e Pipeline da Solução** 🔍 (Entrega: 28/09 | Checkpoint: 14/09)
   - [x] Redação do referencial teórico comparando modelos estatísticos e ML
   - [x] Desenho detalhado do pipeline analítico e arquitetura de dados
   - [x] Definição do cronograma operacional das tarefas
   - [x] Entrega da Etapa 2

3️⃣ **Etapa 3: Análise Exploratória e Modelo Base** 📊 (Entrega: 26/10 | Checkpoint: 05/10)
   - [x] Download automatizado e ingestão dos microdados históricos (2000–2026)
   - [x] Limpeza, tratamento de discrepâncias conhecidas e quebras estruturais
   - [x] Análise exploratória de séries temporais (tendência, sazonalidade, testes ADF/KPSS)
   - [x] Implementação e avaliação do primeiro modelo preditivo base (baseline)
   - [x] Entrega da Etapa 3

4️⃣ **Etapa 4: Modelagem Avançada e Apresentação Final** 🎥 (Entrega: 30/11 | Checkpoint: 09/11)
   - [x] Treinamento de modelos avançados de Aprendizado de Máquina
   - [x] Comparação de desempenho via métricas (MAE, RMSE, MAPE) e validação temporal
   - [x] Notebook final 100% executável e reprodutível
   - [x] Gravação e edição do vídeo de apresentação (5 a 10 min) para o YouTube
   - [x] Entrega Final e publicação dos resultados

---

<p align="center">Universidade Presbiteriana Mackenzie · Ciência de Dados EaD · 2026</p>
