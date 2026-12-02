# Atividade 02 — Estabilidade numérica na difusão de velocidade

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/leonardo2004/Calculo-Numerico/blob/main/02-Estabilidade-Difusao/Atividade02_CalcNumerico.ipynb)

**Autores:** Leonardo Tomasela Leal (170291), Giovanna Maria de Siqueira Junqueira (185218) e Guilherme Miguel Spyrides Leite Ferro (176466)

## Conteúdo

Simulação da difusão de velocidade de um fluido posto em movimento por uma placa (método explícito, `r = νΔt/Δy²`).

- Critério de estabilidade `r ≤ 1/2`: caso A (Δt = 0,001 s, r = 0,4, estável) e caso B (Δt = 0,002 s, r = 0,8, instável).
- Detecção de *overflow* em `float32` e `float64` (falha na iteração 156 e 1198, respectivamente, no caso instável).
- Interpretação física, refinamento da malha (41 pontos), comparação com o perfil estacionário teórico e relação entre instabilidade e overflow.

## Arquivos

- `Atividade02_CalcNumerico.ipynb`

## Como executar

Abra `Atividade02_CalcNumerico.ipynb` no Colab pelo badge acima ou localmente com `jupyter notebook`. 
