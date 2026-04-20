# 📊 Case CDPeers - Análise Estratégica NovaShop

Este repositório contém a resolução do business case de *Data Analytics* focado na operação da NovaShop (E-commerce B2B e B2C).

## 🎯 Objetivo do Projeto
Transformar dados brutos em decisões estratégicas. O desafio consistiu em auditar e analisar uma base de dados com mais de 15.000 pedidos e 3.000 clientes para diagnosticar a causa raiz operacional do aumento nas taxas de cancelamento, devoluções e escalada no volume de tickets de suporte da empresa.

## 🗂️ Estrutura do Repositório

* `case_novashop.ipynb`: Notebook principal contendo todo o processo de ETL (limpeza e governança), testes estatísticos, EDA (Análise Exploratória) e o Plano de Ação Estratégico.
* `requirements.txt`: Lista de bibliotecas necessárias para execução do ambiente.
* `data/`: Diretório contendo os arquivos `.csv` fornecidos para a análise.
* `output/`: Diretório onde as visualizações executivas e gráficos gerados pelo código são salvos automaticamente.

## 🛠️ Tecnologias Utilizadas
* **Linguagem:** Python
* **Manipulação de Dados:** Pandas, NumPy
* **Análise Estatística:** SciPy (Teste-T de Welch)
* **Visualização de Dados:** Matplotlib, Seaborn
* **Ambiente:** Jupyter Notebook

## 🚀 Como executar este projeto

1. Certifique-se de ter o Python instalado na sua máquina (recomendado **Python 3.10+**).
2. Clone este repositório ou baixe os arquivos.
3. (Opcional, mas recomendado) Crie um ambiente virtual:
   ```bash
   python -m venv venv
   source venv/bin/activate  # No Windows use: venv\Scripts\activate
   ```
4. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
5. Inicie o Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
6. Abra o arquivo `case_novashop.ipynb` e execute as células sequencialmente (`Restart & Run All`).

## 📌 Destaques da Análise (Teaser Executivo)
A investigação contida no notebook responde aos requisitos técnicos do case e vai além, entregando um diagnóstico de negócio que revela:
- **A ineficiência do Paid Search:** Como o canal responsável pelo maior custo de aquisição está gerando uma taxa de cancelamento próxima a 31%.
- **O Risco no B2B:** A comprovação estatística da assimetria de receita (ticket B2B ~6x maior) e o risco de atrito logístico neste segmento.
- **A "Dívida Operacional":** O rastreio do colapso do suporte (~41% de tickets sem resolução) até a quebra de escalabilidade ocorrida no pico da Black Friday de 2023.