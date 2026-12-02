# Cálculo Numérico

Repositório com as atividades e listas de exercícios da disciplina de **Cálculo Numérico** (UNIFESP, Profa. Raquel Lobosco).
Cada pasta contém um notebook Jupyter/Google Colab, com a resolução, o código em Python e as análises, além de um `README.md` próprio.

## Atividades

| # | Pasta | Tema | Notebook |
|---|-------|------|----------|
| 00 | [00-Literatura-Matematica](00-Literatura-Matematica) | Análise de *O Homem que Calculava* (Malba Tahan) | [README](00-Literatura-Matematica/README.md) |
| 01 | [01-Erros-Numericos](01-Erros-Numericos) | Arredondamento, truncamento e propagação de erros (vazão de Poiseuille, nanocateter) | [notebook](01-Erros-Numericos/Atividade01_CalcNumerico.ipynb) |
| 02 | [02-Estabilidade-Difusao](02-Estabilidade-Difusao) | Estabilidade de método explícito, difusão de velocidade e overflow | [notebook](02-Estabilidade-Difusao/Atividade02_CalcNumerico.ipynb) |
| 03 | [03-Zeros-de-Funcoes](03-Zeros-de-Funcoes) | Bisseção, Newton e Secante | [notebook](03-Zeros-de-Funcoes/Atividade03_CalcNumerico.ipynb) |
| 04 | [04-Eliminacao-de-Gauss](04-Eliminacao-de-Gauss) | Animação passo a passo da eliminação de Gauss | [notebook](04-Eliminacao-de-Gauss/Matriz_Gauss.ipynb) |
| 05 | [05-Sistemas-Lineares](05-Sistemas-Lineares) | Lista de sistemas lineares: Gauss, posto e aplicação térmica | [notebook](05-Sistemas-Lineares/Sistemas_Lineares.ipynb) |
| 06 | [06-Gauss-Seidel](06-Gauss-Seidel) | Método iterativo de Gauss–Seidel e relatório em PDF | [notebook](06-Gauss-Seidel/Gauss_Seidel.ipynb) |
| 07 | [07-Interpolacao-Polinomial](07-Interpolacao-Polinomial) | Interpolação polinomial (Lagrange) | [notebook](07-Interpolacao-Polinomial/Atividade_Interpolacao_Polinomial.ipynb) |
| 08 | [08-Erros-de-Interpolacao](08-Erros-de-Interpolacao) | Erros de interpolação numa barra aquecida | [notebook](08-Erros-de-Interpolacao/Tarefa_Interpolacao_Erros.ipynb) |
| – | [extras/cola-python](extras/cola-python) | Cola de Python em LaTeX | [colapython.pdf](extras/cola-python/colapython.pdf) |

## Como executar

Cada notebook pode ser aberto direto no Google Colab (badge no topo do arquivo) ou localmente:

```bash
pip install numpy pandas matplotlib pillow jupyter
jupyter notebook
```

A atividade 01 também usa o [Manim](https://www.manim.community/) (opcional, só para a animação extra) e a 03 usa `ipywidgets`.

## Autor

Leonardo Tomasela Leal – RA 170291

Os demais integrantes de cada atividade estão listados no README da respectiva pasta.
