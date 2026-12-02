# Atividade 00 — Literatura matemática

**Autor:** Leonardo Tomasela Leal (170291)

**Obra analisada:** TAHAN, Malba. *O Homem que Calculava*. Rio de Janeiro: Record.

**Onde comprar:** [página do livro no site da Editora Record](https://www.record.com.br/en/products/o-homem-que-calculava) · [edição comemorativa](https://www.record.com.br/en/products/o-homem-que-calculava-edicao-comemorativa) · [exemplares usados na Estante Virtual](https://www.estantevirtual.com.br/livro/o-homem-que-calculava-FW0-5701-000-BK)

---

## 1. Sobre a obra

*O Homem que Calculava* é um romance brasileiro de **Malba Tahan**, pseudônimo do professor e escritor carioca Júlio César de Mello e Souza (1895–1974). Ele criou um autor "árabe" fictício para dar o clima das *Mil e Uma Noites* a histórias de matemática, e isso fez do livro um clássico da divulgação matemática em português.

O narrador, Hanak Tade Maia, encontra no deserto o jovem persa **Beremiz Samir**, um calculista de Khamat. Os dois viajam juntos até Bagdá. No caminho, Beremiz resolve disputas e charadas usando só o raciocínio matemático, e por isso conquista a admiração de xeques, do califa e de sábios da corte.

## 2. Resumo dos episódios mais marcantes

| Episódio | Problema | Ideia matemática |
|---|---|---|
| **Os 35 camelos** | Três irmãos herdaram 35 camelos para dividir em 1/2, 1/3 e 1/9. Beremiz soma o seu próprio camelo (36), entrega 18, 12 e 4, e sobram dois camelos: o dele, que ele retoma, e mais um. | Frações cuja soma é 17/18, menor que 1: a divisão "exata" deixa um resto. |
| **Os oito pães** | Dois viajantes dividem 5 e 3 pães com um terceiro, que paga 8 moedas. A divisão "óbvia" seria 5 e 3. Beremiz propõe 7 e 1. | Proporcionalidade e justiça, ou seja, a diferença entre o resultado "matematicamente certo" e o mais justo. |
| **O tabuleiro de xadrez** | Um grão de trigo na 1ª casa, dois na 2ª, quatro na 3ª, e assim por diante. | Progressão geométrica: o total é 2⁶⁴ − 1 ≈ 1,8 × 10¹⁹ grãos. |
| **Os quatro quatros** | Escrever os números inteiros usando exatamente quatro algarismos 4 e operações. | Criatividade combinatória e operações elementares. |

## 3. Análise

### 3.1 Por que o livro é interessante

O principal acerto do livro é mostrar a matemática **dentro de situações humanas**: heranças, comércio, jogos, disputas e honra. O problema nunca aparece como exercício solto. Ele nasce de um conflito, e a solução de Beremiz costuma resolver também o conflito. Isso torna o conteúdo memorável e mostra que a matemática serve para decidir, para convencer e para fazer justiça.

Outro ponto forte é o personagem. Beremiz explica o raciocínio passo a passo, com humildade e sem arrogância, e por isso funciona como um bom professor. O livro também defende, sem pregar, que a matemática é bela e acessível a qualquer um, e não só a especialistas.

Uma ressalva honesta: a linguagem, o cenário e a visão de mundo são de meados do século XX, e algumas passagens soam datadas e idealizadas. Isso não atrapalha, e ainda deixa o livro com valor histórico e literário.

### 3.2 Relação com Cálculo Numérico

Vários episódios conversam diretamente com o que vimos na disciplina.

- **Os 35 camelos e o resto da divisão.** A soma 1/2 + 1/3 + 1/9 é 17/18, e não 1. Dividir 35 camelos exatamente nessas frações daria 33,06 camelos, e os 1,94 restantes ficariam sem destino. O "truque" de Beremiz distribui esse resíduo de forma que cada herdeiro receba **mais** do que a fração a que tinha direito. É uma situação parecida com a de **arredondamento e truncamento** (Atividade 01): quando o modelo não fecha exatamente, é preciso decidir para onde vai o erro.

- **O tabuleiro e o overflow.** O total de grãos é 2⁶⁴ − 1 = 18 446 744 073 709 551 615. Em ponto flutuante `float64` (precisão de 53 bits), esse valor **não é representável**: o computador o arredonda para 2⁶⁴ e perde 1 unidade (conferi em Python: `float(2**64-1) == 2.0**64` é `True`). Em `float32` o valor cabe na faixa de representação (máx. ≈ 3,4 × 10³⁸), mas com poucos dígitos significativos. É o mesmo tema da **Atividade 02**: o tipo numérico limita faixa e precisão, e crescimento exponencial leva rápido a esses limites.

- **Os oito pães e a escolha do critério.** A divisão 5 e 3 e a divisão 7 e 1 são ambas "corretas", mas respondem a perguntas diferentes. Em métodos numéricos também é assim: a resposta depende do **critério** escolhido (erro absoluto ou relativo, tolerância, norma), e é preciso justificar essa escolha.

- **O cálculo mental como algoritmo.** Beremiz decompõe problemas em passos simples e verifica o resultado, que é a essência de um algoritmo numérico: procedimento finito, passo a passo e verificável.

### 3.3 Conclusão

*O Homem que Calculava* mostra que a matemática pode ser narrada, e que ouvir uma boa história ajuda a entender o conceito. Para quem estuda Cálculo Numérico, o livro ainda lembra uma ideia central da disciplina: o que a matemática afirma e o que o computador consegue representar nem sempre coincidem. Saber *interpretar* o resultado, como Beremiz faz com os camelos e os pães, é parte do trabalho.

---

## Referência

TAHAN, Malba. *O Homem que Calculava*. Rio de Janeiro: Record, 2021. 100. ed.
