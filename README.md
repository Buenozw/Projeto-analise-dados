# Projeto 1 — Análise de dados do zero ao dashboard 🤘

**Fase 1 do plano pra virar Engenheiro de IA — semanas 1 a 6**

## O que é

Pegar um dataset público, limpar, analisar com Pandas e mostrar o resultado num dashboard simples. É o projeto que prova que você sabe lidar com dado sujo, que é 80% do trabalho real.

## Dataset escolhido

**Titanic** — `https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv`

Por quê? É público, pequeno, vem sujo de propósito (valores nulos em `Age`, `Cabin`, `Embarked`) e dá pra responder perguntas de verdade. Baixe para `data/titanic.csv` antes de rodar o notebook.

Outras opções, se quiser trocar depois: vendas de videogames, preços de casas, ou dados do IBGE.

## As 3 perguntas do projeto

1. Qual foi a taxa de sobrevivência por classe (`Pclass`)?
2. Sexo e idade influenciaram na sobrevivência?
3. Tarifa (`Fare`) e porto de embarque (`Embarked`) têm relação com a sobrevivência?

## Como rodar

```bash
python -m venv venv
source venv/bin/activate  # no Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/01-analise-titanic.ipynb
```

## Estrutura

```text
projeto-1-analise-dados/
├── README.md
├── CHECKLIST.md
├── requirements.txt
├── .gitignore
├── data/
│   └── titanic.csv  # baixar do link acima, não commitar dados grandes
└── notebooks/
    └── 01-analise-titanic.ipynb
```

## Dashboard

O notebook já gera os 3 gráficos principais. O próximo passo, quando quiser, é transformar isso num dashboard com Streamlit (`streamlit run app.py`) — fica pra fechar a Fase 1.

## Sessão de 60 a 90 min

1. Criar o repositório no GitHub e subir este esqueleto
2. Baixar o dataset e carregar com Pandas
3. Limpar os dados e responder as 3 perguntas
4. Gerar os gráficos e escrever o resumo no README
