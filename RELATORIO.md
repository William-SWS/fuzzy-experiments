# Relatório de implementação: sistemas fuzzy para a vazão de uma caldeira

Registro, em ordem de execução, do que foi implementado, da metodologia e dos resultados. As tabelas e figuras são as geradas pelo notebook [`notebooks/caldeira_fuzzy.ipynb`](notebooks/caldeira_fuzzy.ipynb); cada tabela também existe em PNG na pasta [`figuras/`](figuras/). Este texto é uma cópia dos resultados no momento da escrita: se o notebook mudar, vale o que ele gerar.

## 0. Problema e escopo

Estimar a vazão de saída de uma caldeira (0 a 3 m³/s) a partir da temperatura (800 a 1200 °C) e da pressão (4 a 12 atm), com dois sistemas fuzzy, e avaliá-los nos itens a–j do enunciado.

**Premissas adotadas sem consulta** (registradas em [`tickets/spec.md`](tickets/spec.md)):

- os dois sistemas são um Mamdani e um Takagi-Sugeno de ordem zero;
- os parâmetros do enunciado não são ajustados para reduzir o erro;
- o trabalho todo fica em um único notebook.

## 1. Metodologia geral

**Ferramentas:** Python, NumPy, pandas, Matplotlib, SciPy e scikit-fuzzy 0.5.0. Dependências em [`requirements.txt`](requirements.txt).

**Organização do código**

- Parâmetros e regras definidos uma única vez (`UNIVERSOS`, `TERMOS`, `REGRAS`).
- Uma só interface, `avaliar(sistema, T, P, e=, defuzz=, clipping=)`, usada por todos os itens. Ela devolve `NaN` quando não há saída.
- Cada tabela é gravada em Markdown (`tabelas.md`) e PNG; cada gráfico, em PNG.

**Verificação:** células com `assert` dentro do próprio notebook. A execução do zero com `nbconvert` falha se qualquer conferência falhar:

```bash
python -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/jupyter nbconvert --to notebook --execute --inplace notebooks/caldeira_fuzzy.ipynb
```

**Não verificado:** o notebook ainda não foi executado no Google Colab.

## 2. Sistema Mamdani (ticket 01, itens a e b)

### Método

Fuzzificação *singleton*, 9 regras, conectivo "E" pelo mínimo, implicação pelo mínimo, agregação pelo máximo e defuzzificação pelo centroide:

$$\alpha_r=\min(\mu_{A_r}(T),\mu_{B_r}(P)),\quad \mu(v)=\max_r\min(\alpha_r,\mu_{C_r}(v)),\quad v^*=\frac{\int v\,\mu(v)\,dv}{\int\mu(v)\,dv}$$

Discretização: 1 °C em T, 0,001 atm em P e 0,001 m³/s na vazão.

**Variáveis linguísticas**

| Variável linguística   | Papel   | Universo   | Termos                                      |
|:-----------------------|:--------|:-----------|:--------------------------------------------|
| Temperatura (°C)       | entrada | 800 a 1200 | Baixa, Média, Alta                          |
| Pressão (atm)          | entrada | 4 a 12     | Baixa, Média, Alta                          |
| Vazão (m³/s)           | saída   | 0 a 3      | Baixa, Média-Baixa, Média, Média-Alta, Alta |

**Funções de pertinência**

| Variável         | Termo       | Forma       | Parâmetros             |
|:-----------------|:------------|:------------|:-----------------------|
| Temperatura (°C) | Baixa       | trapezoidal | 800; 800; 850; 900     |
| Temperatura (°C) | Média       | triangular  | 850; 950; 1050         |
| Temperatura (°C) | Alta        | trapezoidal | 1000; 1050; 1200; 1200 |
| Pressão (atm)    | Baixa       | gaussiana   | 4; 1                   |
| Pressão (atm)    | Média       | gaussiana   | 8; 1.5                 |
| Pressão (atm)    | Alta        | gaussiana   | 12; 1                  |
| Vazão (m³/s)     | Baixa       | trapezoidal | 0.0; 0.0; 0.5; 0.8     |
| Vazão (m³/s)     | Média-Baixa | triangular  | 0.5; 0.9; 1.3          |
| Vazão (m³/s)     | Média       | triangular  | 1.0; 1.5; 2.0          |
| Vazão (m³/s)     | Média-Alta  | triangular  | 1.7; 2.2; 2.6          |
| Vazão (m³/s)     | Alta        | trapezoidal | 2.3; 2.6; 3.0; 3.0     |

![Funções de pertinência](figuras/funcoes_pertinencia.png)

**Base de regras (vazão para cada par T e P)**

| T \ P   | Baixa       | Média       | Alta       |
|:--------|:------------|:------------|:-----------|
| Baixa   | Baixa       | Média-Baixa | Média      |
| Média   | Média-Baixa | Média       | Média-Alta |
| Alta    | Média       | Média-Alta  | Alta       |

### Cálculo passo a passo (teste 6: T = 880 °C, P = 11 atm)

**Passo 1: fuzzificação de T = 880 °C e P = 11 atm**

| Entrada          | Termo   | Pertinência   |
|:-----------------|:--------|:--------------|
| Temperatura (°C) | Baixa   | 0.4000        |
| Temperatura (°C) | Média   | 0.3000        |
| Temperatura (°C) | Alta    | 0.0000        |
| Pressão (atm)    | Baixa   | 0.0000        |
| Pressão (atm)    | Média   | 0.1353        |
| Pressão (atm)    | Alta    | 0.6065        |

**Passo 2: regras com ativação a partir de 0,0001**

| Regra   | T     | P     | μ(T)   | μ(P)   | Ativação (mín)   | Vazão       |
|:--------|:------|:------|:-------|:-------|:-----------------|:------------|
| 2       | Baixa | Média | 0.4000 | 0.1353 | 0.1353           | Média-Baixa |
| 3       | Baixa | Alta  | 0.4000 | 0.6065 | 0.4000           | Média       |
| 5       | Média | Média | 0.3000 | 0.1353 | 0.1353           | Média       |
| 6       | Média | Alta  | 0.3000 | 0.6065 | 0.3000           | Média-Alta  |

![Agregação e centroide no teste 6](figuras/passo_a_passo_teste6.png)

O cálculo refeito sem o motor da biblioteca e o resultado do scikit-fuzzy coincidem: 1,6496 m³/s.

### Resultados

**Mamdani: saídas e erro relativo nos testes**

| Teste   | Temperatura   | Pressão   | Vazão (fuzzy)   | Vazão (desejada)   | Erro relativo (%)   |
|:--------|:--------------|:----------|:----------------|:-------------------|:--------------------|
| 1       | 850           | 8         | 0.9002          | 1.01               | 10.87               |
| 2       | 900           | 4.5       | 0.9974          | 0.42               | 137.47              |
| 3       | 1000          | 9         | 1.5139          | 1.63               | 7.12                |
| 4       | 1100          | 6         | 1.9704          | 1.70               | 15.90               |
| 5       | 1150          | 10        | 2.2624          | 2.43               | 6.90                |
| 6       | 880           | 11        | 1.6496          | 1.47               | 12.21               |
| 7       | 950           | 7         | 1.4914          | 1.01               | 47.67               |
| 8       | 1049          | 5         | 1.6166          | 1.26               | 28.30               |
| 9       | 1089          | 7         | 2.1512          | 1.74               | 23.63               |
| 10      | 1170          | 9         | 2.1720          | 2.15               | 1.03                |
| ERM     |               |           |                 |                    | 29.11               |

### Problemas encontrados na biblioteca

- O estado fica guardado nas variáveis fuzzy, indexado por `id(sistema)` e pelas entradas. Compartilhar variáveis entre sistemas misturou resultados. Cada configuração agora cria as suas e reinicia a simulação antes de cada cálculo.
- Sem nenhuma regra ativa, a média dos máximos devolvia 1,5 (o meio do universo). A interface passou a devolver `NaN`.

## 3. Sistema Sugeno e comparação (ticket 02, itens a e b)

### Método

Mesmas entradas, pertinências, regras e "E" pelo mínimo. Cada consequente vira uma constante e a saída é a média ponderada:

$$v^*=\frac{\sum_r\alpha_r z_r}{\sum_r\alpha_r}$$

**Sugeno: constantes de saída**

| Termo de vazão   | Constante z (m³/s)   | Justificativa         |
|:-----------------|:---------------------|:----------------------|
| Baixa            | 0.3308               | centroide do trapézio |
| Média-Baixa      | 0.9000               | pico do triângulo     |
| Média            | 1.5000               | pico do triângulo     |
| Média-Alta       | 2.2000               | pico do triângulo     |
| Alta             | 2.7182               | centroide do trapézio |

**Conferência:** dois casos calculados à mão (T = 1100, P = 8: 2,19994; teste 6: 1,6327) e comparação com uma reimplementação independente em 5.000 pontos aleatórios, feita fora do notebook.

### Resultados

**Comparação nos testes do enunciado**

| Teste             | T    | P   | Desejada   | Mamdani   | Erro M (%)   | Sugeno   | Erro S (%)   |
|:------------------|:-----|:----|:-----------|:----------|:-------------|:---------|:-------------|
| 1                 | 850  | 8   | 1.01       | 0.9002    | 10.87        | 0.9000   | 10.89        |
| 2                 | 900  | 4.5 | 0.42       | 0.9974    | 137.47       | 0.9697   | 130.88       |
| 3                 | 1000 | 9   | 1.63       | 1.5139    | 7.12         | 1.5152   | 7.04         |
| 4                 | 1100 | 6   | 1.70       | 1.9704    | 15.90        | 2.0266   | 19.21        |
| 5                 | 1150 | 10  | 2.43       | 2.2624    | 6.90         | 2.3283   | 4.18         |
| 6                 | 880  | 11  | 1.47       | 1.6496    | 12.21        | 1.6327   | 11.07        |
| 7                 | 950  | 7   | 1.01       | 1.4914    | 47.67        | 1.4918   | 47.70        |
| 8                 | 1049 | 5   | 1.26       | 1.6166    | 28.30        | 1.6165   | 28.29        |
| 9                 | 1089 | 7   | 1.74       | 2.1512    | 23.63        | 2.1904   | 25.89        |
| 10                | 1170 | 9   | 2.15       | 2.1720    | 1.03         | 2.2071   | 2.66         |
| ERM               |      |     |            |           | 29.11        |          | 28.78        |
| ERM sem o teste 2 |      |     |            |           | 17.07        |          | 17.44        |

**Regras que dominam cada teste**

| Teste   | Desejada   | Regras com ativação ≥ 0,01: consequente (ativação)                                |
|:--------|:-----------|:----------------------------------------------------------------------------------|
| 1       | 1.01       | R2 Média-Baixa (1.000)                                                            |
| 2       | 0.42       | R4 Média-Baixa (0.500); R5 Média (0.066)                                          |
| 3       | 1.63       | R5 Média (0.500); R6 Média-Alta (0.011)                                           |
| 4       | 1.70       | R7 Média (0.135); R8 Média-Alta (0.411)                                           |
| 5       | 2.43       | R8 Média-Alta (0.411); R9 Alta (0.135)                                            |
| 6       | 1.47       | R2 Média-Baixa (0.135); R3 Média (0.400); R5 Média (0.135); R6 Média-Alta (0.300) |
| 7       | 1.01       | R4 Média-Baixa (0.011); R5 Média (0.801)                                          |
| 8       | 1.26       | R4 Média-Baixa (0.010); R5 Média (0.010); R7 Média (0.607); R8 Média-Alta (0.135) |
| 9       | 1.74       | R7 Média (0.011); R8 Média-Alta (0.801)                                           |
| 10      | 2.15       | R8 Média-Alta (0.801); R9 Alta (0.011)                                            |

**Efeito da constante de Média-Alta**

| Teste                 | Mamdani   | Sugeno (pico)   | Sugeno (centroide em Média-Alta)   |
|:----------------------|:----------|:----------------|:-----------------------------------|
| 1                     | 0.9002    | 0.9000          | 0.9000                             |
| 2                     | 0.9974    | 0.9697          | 0.9697                             |
| 3                     | 1.5139    | 1.5152          | 1.5145                             |
| 4                     | 1.9704    | 2.0266          | 2.0016                             |
| 5                     | 2.2624    | 2.3283          | 2.3033                             |
| 6                     | 1.6496    | 1.6327          | 1.6224                             |
| 7                     | 1.4914    | 1.4918          | 1.4918                             |
| 8                     | 1.6166    | 1.6165          | 1.6105                             |
| 9                     | 2.1512    | 2.1904          | 2.1575                             |
| 10                    | 2.1720    | 2.2071          | 2.1742                             |
| ERM (%)               | 29.11     | 28.78           | 28.28                              |
| ERM sem o teste 2 (%) | 17.07     | 17.44           | 16.88                              |

### Leitura

- Sugeno 28,78% contra Mamdani 29,11%: empate na prática. Sem o teste 2 a ordem se inverte.
- A ordem também depende da constante escolhida para Média-Alta.
- Os maiores erros (testes 2, 7, 8 e 9) acontecem onde a vazão desejada fica abaixo do que as regras dominantes indicam. Trocar o sistema muda pouco esses erros.

## 4. Superfícies de saída (ticket 03, item c)

### Método

Os dois sistemas avaliados em uma grade de 81 × 81 pontos (passos de 5 °C e 0,1 atm).

![Superfícies 3D](figuras/superficies_3d.png)

![Curvas de nível](figuras/curvas_de_nivel.png)

![Diferença entre Sugeno e Mamdani](figuras/diferenca_sugeno_mamdani.png)

### Resultados

**Superfícies: faixa de saída e influência de cada entrada (m³/s)**

| Sistema   | Vazão mínima   | Vazão máxima   | Variação média ao percorrer T   | Variação média ao percorrer P   |
|:----------|:---------------|:---------------|:--------------------------------|:--------------------------------|
| Mamdani   | 0.3461         | 2.6967         | 1.2145                          | 1.1554                          |
| Sugeno    | 0.3466         | 2.7038         | 1.2577                          | 1.1857                          |

**Maior variação da vazão ao percorrer cada faixa de T (m³/s)**

| Faixa de T (°C)   | Mamdani   | Sugeno   |
|:------------------|:----------|:---------|
| 800 a 850         | 0.0000    | 0.0000   |
| 850 a 900         | 0.6369    | 0.6788   |
| 900 a 1000        | 0.0266    | 0.0343   |
| 1000 a 1050       | 0.6664    | 0.7043   |
| 1050 a 1200       | 0.0000    | 0.0000   |

**Inclinação média da vazão em P (m³/s por atm)**

| Faixa de P (atm)   | Mamdani   | Sugeno   |
|:-------------------|:----------|:---------|
| 4 a 5              | 0.1100    | 0.1035   |
| 5 a 7              | 0.2344    | 0.2492   |
| 7 a 9              | 0.0111    | 0.0111   |
| 9 a 11             | 0.2197    | 0.2322   |
| 11 a 12            | 0.1150    | 0.0972   |

**Vazão no patamar central de temperatura (m³/s)**

| Sistema   | P (atm)   | T = 900   | T = 950   | T = 1000   |
|:----------|:----------|:----------|:----------|:-----------|
| Mamdani   | 5         | 1.0714    | 1.0563    | 1.0714     |
| Mamdani   | 11        | 1.9908    | 2.0076    | 1.9908     |
| Sugeno    | 5         | 1.0278    | 1.0095    | 1.0278     |
| Sugeno    | 11        | 2.0509    | 2.0723    | 2.0509     |

### Leitura

- As superfícies são uma escada. A temperatura quase só altera a vazão em 850–900 °C e 1000–1050 °C.
- A pressão atua mais em 5–7 atm e 9–11 atm.
- A saída fica entre cerca de 0,35 e 2,70 m³/s: o controlador não comanda os extremos de 0 e 3.
- No patamar central há curvatura não monotônica (a 5 atm a vazão cai de 900 para 950 °C), a ser medida no item h.

## 5. Matriz 10 × 10 e interpolação (ticket 04, itens d e e)

### Método

Dez pontos igualmente espaçados por eixo, extremos incluídos. Entradas intermediárias são estimadas por interpolação bilinear (`RegularGridInterpolator`), conferida com um cálculo manual. As cinco entradas novas ficam a até 10 °C e 0,2 atm dos testes 2, 3, 5, 6 e 8 (escolha deste trabalho).

**Matriz 10 × 10 de vazão (m³/s): Mamdani**

| T \ P   | 4.00   | 4.89   | 5.78   | 6.67   | 7.56   | 8.44   | 9.33   | 10.22   | 11.11   | 12.00   |
|:--------|:-------|:-------|:-------|:-------|:-------|:-------|:-------|:--------|:--------|:--------|
| 800.0   | 0.3461 | 0.4257 | 0.6901 | 0.8749 | 0.8986 | 0.9023 | 0.9393 | 1.1743  | 1.4157  | 1.4793  |
| 844.4   | 0.3461 | 0.4257 | 0.6901 | 0.8749 | 0.8986 | 0.9023 | 0.9393 | 1.1743  | 1.4157  | 1.4793  |
| 888.9   | 0.7441 | 0.8615 | 1.0698 | 1.2791 | 1.3117 | 1.3163 | 1.3517 | 1.5294  | 1.7589  | 1.8551  |
| 933.3   | 0.9363 | 1.0335 | 1.3071 | 1.4769 | 1.4987 | 1.5017 | 1.5294 | 1.7345  | 2.0318  | 2.1305  |
| 977.8   | 0.9381 | 1.0335 | 1.3071 | 1.4769 | 1.4986 | 1.5018 | 1.5294 | 1.7345  | 2.0318  | 2.1276  |
| 1022.2  | 1.3330 | 1.4222 | 1.6365 | 1.8444 | 1.8732 | 1.8765 | 1.8959 | 1.9951  | 2.2876  | 2.4080  |
| 1066.7  | 1.5264 | 1.6055 | 1.8814 | 2.1258 | 2.1644 | 2.1676 | 2.1817 | 2.3232  | 2.5998  | 2.6967  |
| 1111.1  | 1.5264 | 1.6055 | 1.8814 | 2.1258 | 2.1644 | 2.1676 | 2.1817 | 2.3232  | 2.5998  | 2.6967  |
| 1155.6  | 1.5264 | 1.6055 | 1.8814 | 2.1258 | 2.1644 | 2.1676 | 2.1817 | 2.3232  | 2.5998  | 2.6967  |
| 1200.0  | 1.5264 | 1.6055 | 1.8814 | 2.1258 | 2.1644 | 2.1676 | 2.1817 | 2.3232  | 2.5998  | 2.6967  |

**Matriz 10 × 10 de vazão (m³/s): Sugeno**

| T \ P   | 4.00   | 4.89   | 5.78   | 6.67   | 7.56   | 8.44   | 9.33   | 10.22   | 11.11   | 12.00   |
|:--------|:-------|:-------|:-------|:-------|:-------|:-------|:-------|:--------|:--------|:--------|
| 800.0   | 0.3466 | 0.4146 | 0.6828 | 0.8768 | 0.8990 | 0.9011 | 0.9244 | 1.1289  | 1.4116  | 1.4833  |
| 844.4   | 0.3466 | 0.4146 | 0.6828 | 0.8768 | 0.8990 | 0.9011 | 0.9244 | 1.1289  | 1.4116  | 1.4833  |
| 888.9   | 0.7364 | 0.8328 | 0.9858 | 1.2248 | 1.2780 | 1.2850 | 1.3304 | 1.5112  | 1.7398  | 1.8817  |
| 933.3   | 0.9199 | 0.9884 | 1.2711 | 1.4756 | 1.4988 | 1.5015 | 1.5285 | 1.7671  | 2.0969  | 2.1768  |
| 977.8   | 0.9228 | 0.9884 | 1.2711 | 1.4756 | 1.4986 | 1.5017 | 1.5285 | 1.7671  | 2.0969  | 2.1734  |
| 1022.2  | 1.3118 | 1.4108 | 1.6076 | 1.8772 | 1.9272 | 1.9333 | 1.9695 | 2.1143  | 2.3559  | 2.4698  |
| 1066.7  | 1.5194 | 1.6031 | 1.9329 | 2.1715 | 2.1987 | 2.2009 | 2.2211 | 2.3977  | 2.6418  | 2.7038  |
| 1111.1  | 1.5194 | 1.6031 | 1.9329 | 2.1715 | 2.1987 | 2.2009 | 2.2211 | 2.3977  | 2.6418  | 2.7038  |
| 1155.6  | 1.5194 | 1.6031 | 1.9329 | 2.1715 | 2.1987 | 2.2009 | 2.2211 | 2.3977  | 2.6418  | 2.7038  |
| 1200.0  | 1.5194 | 1.6031 | 1.9329 | 2.1715 | 2.1987 | 2.2009 | 2.2211 | 2.3977  | 2.6418  | 2.7038  |

**Interpolação em T = 990 °C e P = 9,2 atm (Mamdani)**

| T do nó   | P do nó   | Vazão no nó   | Peso   |
|:----------|:----------|:--------------|:-------|
| 977.8     | 8.44      | 1.5018        | 0.1087 |
| 977.8     | 9.33      | 1.5294        | 0.6163 |
| 1022.2    | 8.44      | 1.8765        | 0.0412 |
| 1022.2    | 9.33      | 1.8959        | 0.2337 |

### Resultados

**Cinco entradas novas (m³/s): Mamdani**

| Ponto   | T    | P    | Pela matriz   | Direto   | Teste vizinho   | Item (a)   | Erro de interpolação   | Mudança de entrada   | Diferença total   |
|:--------|:-----|:-----|:--------------|:---------|:----------------|:-----------|:-----------------------|:---------------------|:------------------|
| 1       | 910  | 4.7  | 0.9203        | 1.0135   | 2 (900; 4.5)    | 0.9974     | -0.0932                | +0.0161              | -0.0771           |
| 2       | 990  | 9.2  | 1.6264        | 1.5220   | 3 (1000; 9)     | 1.5139     | +0.1044                | +0.0080              | +0.1124           |
| 3       | 1140 | 9.8  | 2.2560        | 2.2244   | 5 (1150; 10)    | 2.2624     | +0.0316                | -0.0380              | -0.0064           |
| 4       | 870  | 10.8 | 1.5309        | 1.5497   | 6 (880; 11)     | 1.6496     | -0.0187                | -0.0999              | -0.1186           |
| 5       | 1040 | 5.2  | 1.5791        | 1.5844   | 8 (1049; 5)     | 1.6166     | -0.0053                | -0.0322              | -0.0375           |

**Cinco entradas novas (m³/s): Sugeno**

| Ponto   | T    | P    | Pela matriz   | Direto   | Teste vizinho   | Item (a)   | Erro de interpolação   | Mudança de entrada   | Diferença total   |
|:--------|:-----|:-----|:--------------|:---------|:----------------|:-----------|:-----------------------|:---------------------|:------------------|
| 1       | 910  | 4.7  | 0.8890        | 0.9774   | 2 (900; 4.5)    | 0.9697     | -0.0884                | +0.0077              | -0.0807           |
| 2       | 990  | 9.2  | 1.6454        | 1.5224   | 3 (1000; 9)     | 1.5152     | +0.1229                | +0.0072              | +0.1301           |
| 3       | 1140 | 9.8  | 2.3138        | 2.2800   | 5 (1150; 10)    | 2.3283     | +0.0338                | -0.0483              | -0.0145           |
| 4       | 870  | 10.8 | 1.5123        | 1.5337   | 6 (880; 11)     | 1.6327     | -0.0214                | -0.0990              | -0.1204           |
| 5       | 1040 | 5.2  | 1.5752        | 1.5726   | 8 (1049; 5)     | 1.6165     | +0.0026                | -0.0438              | -0.0413           |

**Erro de interpolação da matriz 10 × 10 (m³/s)**

| Sistema   | Erro médio   | Erro máximo   | Onde (T; P)   | Máximo em células com quebra de T   | Máximo nas demais células   |
|:----------|:-------------|:--------------|:--------------|:------------------------------------|:----------------------------|
| Mamdani   | 0.0318       | 0.2129        | (900; 10.8)   | 0.2129                              | 0.0387                      |
| Sugeno    | 0.0349       | 0.2746        | (900; 10.8)   | 0.2746                              | 0.0456                      |

![Erro de interpolação](figuras/erro_interpolacao.png)

### Leitura

- Nos pontos 1 e 2 domina o erro de interpolação; nos pontos 4 e 5, a mudança de entrada; no ponto 3 as parcelas se cancelam.
- O erro médio é baixo, mas o máximo chega a 0,21 (Mamdani) e 0,27 m³/s (Sugeno), em células que atravessam quebras das funções de temperatura.

## 6. Operadores alternativos para o "E" (ticket 05, item f)

### Método

O mínimo é comparado com o produto algébrico e o produto limitado (Łukasiewicz) nos dois sistemas, nos 10 testes e na grade de 81 × 81. No Mamdani muda só o "E"; a implicação continua sendo o mínimo. A continuidade é examinada dividindo em 100 partes o pior passo da grade em cada eixo.

**Operadores para o conectivo "E"**

| Norma-t                        | T(a, b)           |
|:-------------------------------|:------------------|
| Mínimo (original)              | min(a, b)         |
| Produto algébrico              | a · b             |
| Produto limitado (Łukasiewicz) | max(0, a + b − 1) |

### Resultados

**Operadores nos testes do enunciado: Mamdani**

| Teste                 | Desejada   | Mínimo   | Produto   | Produto − Mín   | Łukasiewicz   | Łuk − Mín   |
|:----------------------|:-----------|:---------|:----------|:----------------|:--------------|:------------|
| 1                     | 1.01       | 0.9002   | 0.9002    | +0.0000         | 0.9002        | -0.0000     |
| 2                     | 0.42       | 0.9974   | 0.9572    | -0.0402         | 0.9000        | -0.0974     |
| 3                     | 1.63       | 1.5139   | 1.5082    | -0.0057         | 1.5000        | -0.0139     |
| 4                     | 1.70       | 1.9704   | 1.9704    | +0.0000         | 1.9704        | -0.0000     |
| 5                     | 2.43       | 2.2624   | 2.2624    | +0.0000         | 2.2624        | +0.0000     |
| 6                     | 1.47       | 1.6496   | 1.6823    | +0.0327         | 1.5000        | -0.1496     |
| 7                     | 1.01       | 1.4914   | 1.4914    | +0.0000         | 1.4914        | +0.0000     |
| 8                     | 1.26       | 1.6166   | 1.6191    | +0.0025         | 1.6116        | -0.0050     |
| 9                     | 1.74       | 2.1512   | 2.1512    | +0.0000         | 2.1512        | +0.0000     |
| 10                    | 2.15       | 2.1720   | 2.1720    | +0.0000         | 2.1720        | +0.0000     |
| ERM (%)               |            | 29.11    | 28.43     |                 | 25.82         |             |
| ERM sem o teste 2 (%) |            | 17.07    | 17.38     |                 | 15.99         |             |

**Operadores nos testes do enunciado: Sugeno**

| Teste                 | Desejada   | Mínimo   | Produto   | Produto − Mín   | Łukasiewicz   | Łuk − Mín   |
|:----------------------|:-----------|:---------|:----------|:----------------|:--------------|:------------|
| 1                     | 1.01       | 0.9000   | 0.9000    | +0.0000         | 0.9000        | +0.0000     |
| 2                     | 0.42       | 0.9697   | 0.9416    | -0.0281         | 0.9000        | -0.0697     |
| 3                     | 1.63       | 1.5152   | 1.5096    | -0.0056         | 1.5000        | -0.0152     |
| 4                     | 1.70       | 2.0266   | 2.0266    | +0.0000         | 2.0266        | -0.0000     |
| 5                     | 2.43       | 2.3283   | 2.3283    | +0.0000         | 2.3283        | +0.0000     |
| 6                     | 1.47       | 1.6327   | 1.6827    | +0.0500         | 1.5000        | -0.1327     |
| 7                     | 1.01       | 1.4918   | 1.4918    | +0.0000         | 1.4918        | +0.0000     |
| 8                     | 1.26       | 1.6165   | 1.6215    | +0.0050         | 1.6150        | -0.0014     |
| 9                     | 1.74       | 2.1904   | 2.1904    | +0.0000         | 2.1904        | +0.0000     |
| 10                    | 2.15       | 2.2071   | 2.2071    | +0.0000         | 2.2071        | +0.0000     |
| ERM (%)               |            | 28.78    | 28.53     |                 | 26.30         |             |
| ERM sem o teste 2 (%) |            | 17.44    | 17.90     |                 | 16.52         |             |

**Operadores: diferença em relação ao mínimo na grade (m³/s)**

| Sistema   | Operador    | Sem saída (% da grade)   | Diferença média (módulo)   | Diferença extrema (T; P)   |
|:----------|:------------|:-------------------------|:---------------------------|:---------------------------|
| Mamdani   | Mínimo      | 0.00                     | —                          | —                          |
| Mamdani   | Produto     | 0.00                     | 0.0103                     | -0.1815 (865; 10)          |
| Mamdani   | Łukasiewicz | 6.52                     | 0.0353                     | -0.5141 (865; 10.3)        |
| Sugeno    | Mínimo      | 0.00                     | —                          | —                          |
| Sugeno    | Produto     | 0.00                     | 0.0090                     | +0.1629 (1035; 5.9)        |
| Sugeno    | Łukasiewicz | 6.52                     | 0.0336                     | +0.5507 (1035; 5.7)        |

![Diferenças em relação ao mínimo; cinza indica ausência de saída](figuras/operadores_diferencas.png)

**Operadores: quedas e continuidade da superfície (m³/s)**

| Sistema   | Operador    | Maior queda em T   | Maior queda em P   | Pior passo em T / subpasso   | Pior passo em P / subpasso   |
|:----------|:------------|:-------------------|:-------------------|:-----------------------------|:-----------------------------|
| Mamdani   | Mínimo      | 0.0087             | 0.0000             | 0.1894 / 0.0021              | 0.0563 / 0.0006              |
| Mamdani   | Produto     | 0.0026             | 0.0012             | 0.1300 / 0.0015              | 0.0632 / 0.0006              |
| Mamdani   | Łukasiewicz | 0.2084             | 0.1769             | 0.6521 / 0.0159              | 0.3511 / 0.0051              |
| Sugeno    | Mínimo      | 0.0109             | 0.0000             | 0.2419 / 0.0030              | 0.0541 / 0.0006              |
| Sugeno    | Produto     | 0.0000             | 0.0000             | 0.1273 / 0.0014              | 0.0469 / 0.0005              |
| Sugeno    | Łukasiewicz | 0.2021             | 0.1789             | 0.7000 / 0.7000              | 0.3500 / 0.0061              |

**Transição abrupta com Łukasiewicz (m³/s)**

| T (°C), com P = 11,1   | Mamdani: Mínimo   | Mamdani: Łukasiewicz   | Sugeno: Mínimo   | Sugeno: Łukasiewicz   |
|:-----------------------|:------------------|:-----------------------|:-----------------|:----------------------|
| 883.25                 | 1.6935            | 1.5000                 | 1.6791           | 1.5000                |
| 883.31                 | 1.6941            | 1.5448                 | 1.6796           | 1.5630                |
| 883.325                | 1.6943            | 1.6777                 | 1.6798           | 1.7256                |
| 883.34                 | 1.6944            | 1.9361                 | 1.6799           | 1.9764                |
| 883.4                  | 1.6950            | 2.1500                 | 1.6805           | 2.2000                |

### Leitura

- O produto muda pouco, suaviza as rampas e elimina no Sugeno a queda em T do patamar central.
- O Łukasiewicz deixa 6,52% da grade sem saída e cria transições quase em degrau. Com estas funções e regras, não é utilizável sem uma saída de reserva.
- O menor ERM do Łukasiewicz não revela esses defeitos, porque nenhum dos 10 testes cai numa zona sem saída.
- A verificação de continuidade por "pior passo" não detectou a transição abrupta do Mamdani; ela foi examinada à parte.

## 7. Métodos de defuzzificação (ticket 06, item g)

### Método

- Mamdani: centroide (original), bissetor e média dos máximos.
- Sugeno: média ponderada (original) e soma ponderada.

O bissetor divide a área ao meio; é essa a descrição que as notas de Tanscheit dão ao "centro de gravidade", mas ele não é o centroide. Bissetor e média dos máximos foram recalculados à parte em 1.681 pontos: o bissetor confere (desvio de até 1,8 × 10⁻⁶), e a média dos máximos diverge em 82 pontos, todos em P = 5,6 ou 10,4 atm, onde duas gaussianas empatam e o arredondamento da biblioteca escolhe um lado.

### Resultados

**Defuzzificação nos testes (3 primeiros métodos: Mamdani; 2 últimos: Sugeno)**

| Teste                 | Desejada   | Centroide   | Bissetor   | Média dos máximos   | Média ponderada   | Soma ponderada   |
|:----------------------|:-----------|:------------|:-----------|:--------------------|:------------------|:-----------------|
| 1                     | 1.01       | 0.9002      | 0.9000     | 0.9000              | 0.9000            | 0.9006           |
| 2                     | 0.42       | 0.9974      | 0.9458     | 0.8998              | 0.9697            | 0.5486           |
| 3                     | 1.63       | 1.5139      | 1.5067     | 1.5000              | 1.5152            | 0.7744           |
| 4                     | 1.70       | 1.9704      | 2.0451     | 2.1703              | 2.0266            | 1.1075           |
| 5                     | 2.43       | 2.2624      | 2.2306     | 2.1705              | 2.3283            | 1.2723           |
| 6                     | 1.47       | 1.6496      | 1.6449     | 1.4996              | 1.6327            | 1.5848           |
| 7                     | 1.01       | 1.4914      | 1.4965     | 1.5000              | 1.4918            | 1.2111           |
| 8                     | 1.26       | 1.6166      | 1.5636     | 1.5000              | 1.6165            | 1.2315           |
| 9                     | 1.74       | 2.1512      | 2.1652     | 2.1900              | 2.1904            | 1.7783           |
| 10                    | 2.15       | 2.1720      | 2.1728     | 2.1900              | 2.2071            | 1.7918           |
| ERM (%)               |            | 29.11       | 28.18      | 26.88               | 28.78             | 22.53            |
| ERM sem o teste 2 (%) |            | 17.07       | 17.40      | 17.17               | 17.44             | 21.63            |

![Superfícies por método](figuras/defuzz_superficies.png)

![Cortes das superfícies](figuras/defuzz_cortes.png)

**Defuzzificação: faixa de saída e trechos insensíveis na grade (m³/s)**

| Sistema   | Método            | Vazão mínima   | Vazão máxima   | Pontos acima de 3   | Passos em P sem mudança (%)   |
|:----------|:------------------|:---------------|:---------------|:--------------------|:------------------------------|
| Mamdani   | Centroide         | 0.3461         | 2.6967         | 0                   | 0.0                           |
| Mamdani   | Bissetor          | 0.3321         | 2.7165         | 0                   | 0.0                           |
| Mamdani   | Média dos máximos | 0.2500         | 2.8000         | 0                   | 34.8                          |
| Sugeno    | Média ponderada   | 0.3466         | 2.7038         | 0                   | 0.0                           |
| Sugeno    | Soma ponderada    | 0.3186         | 2.7810         | 0                   | 0.0                           |

**Defuzzificação: quedas e continuidade da superfície (m³/s)**

| Sistema   | Método            | Maior queda em T   | Maior queda em P   | Pior passo em T / subpasso   | Pior passo em P / subpasso   |
|:----------|:------------------|:-------------------|:-------------------|:-----------------------------|:-----------------------------|
| Mamdani   | Centroide         | 0.0087             | 0.0000             | 0.1894 / 0.0021              | 0.0563 / 0.0006              |
| Mamdani   | Bissetor          | 0.0103             | 0.0028             | 0.1635 / 0.0022              | 0.1066 / 0.0011              |
| Mamdani   | Média dos máximos | 0.0035             | 0.3145             | 0.6706 / 0.6681              | 0.9293 / 0.5776              |
| Sugeno    | Média ponderada   | 0.0109             | 0.0000             | 0.2419 / 0.0030              | 0.0541 / 0.0006              |
| Sugeno    | Soma ponderada    | 0.2400             | 0.0915             | 0.4918 / 0.0049              | 0.1510 / 0.0017              |

**Salto da média dos máximos no empate entre pressões**

| P (atm), com T = 990 °C   | Média dos máximos (biblioteca)   |
|:--------------------------|:---------------------------------|
| 10.39                     | 1.5002                           |
| 10.4                      | 2.1635                           |
| 10.41                     | 2.1635                           |

### Leitura

- Bissetor: próximo do centroide e contínuo, um pouco mais inclinado nas transições de pressão.
- Média dos máximos: degraus, saltos e trechos insensíveis.
- Soma ponderada: vales e quedas onde a soma das ativações é menor que 1; nenhum ponto passou de 3 m³/s.
- Os ERMs menores da soma ponderada e da média dos máximos vêm só do teste 2. Sem ele, o centroide é o melhor.
- Escolhas adequadas para o controle: centroide (Mamdani) e média ponderada (Sugeno).

## 8. Monotonicidade (ticket 07, item h)

### Método

- Base de regras: conferido que os consequentes não decrescem em T nem em P.
- Superfícies: grade 201 × 201 (2 °C e 0,04 atm), tolerância de 10⁻⁶ m³/s, nas direções T, P e as duas juntas.
- Duas medidas: queda entre vizinhos (depende do passo) e queda acumulada (maior valor já atingido menos o atual).
- Detector conferido em uma superfície crescente e em quedas conhecidas.

### Resultados

**Monotonicidade na grade 201 × 201 (quedas em m³/s)**

| Sistema   | Direção      | Pares com queda   | Regiões   | Maior queda entre vizinhos   | Maior queda acumulada   | Onde (T; P)   |
|:----------|:-------------|:------------------|:----------|:-----------------------------|:------------------------|:--------------|
| Mamdani   | T (P fixa)   | 2286 (5.69%)      | 7         | 0.003957                     | 0.026620                | (1000; 11.32) |
| Mamdani   | P (T fixa)   | 0 (0.00%)         | 0         | 0.000000                     | 0.000000                | —             |
| Mamdani   | T e P juntos | 0 (0.00%)         | 0         | 0.000000                     | 0.000000                | —             |
| Sugeno    | T (P fixa)   | 2364 (5.88%)      | 7         | 0.004963                     | 0.034415                | (1000; 11.36) |
| Sugeno    | P (T fixa)   | 4 (0.01%)         | 3         | 0.000067                     | 0.000099                | (1044; 8.84)  |
| Sugeno    | T e P juntos | 0 (0.00%)         | 0         | 0.000000                     | 0.000000                | —             |

![Regiões não monotônicas](figuras/regioes_nao_monotonicas.png)

**Regiões não monotônicas (retângulo que envolve cada uma)**

| Sistema   | Direção    | T (°C)      | P (atm)       | Pares   | Queda acumulada   |
|:----------|:-----------|:------------|:--------------|:--------|:------------------|
| Mamdani   | T (P fixa) | 878 a 880   | 10.36 a 10.36 | 1       | 0.000092          |
| Mamdani   | T (P fixa) | 900 a 950   | 4.00 a 5.16   | 481     | 0.022827          |
| Mamdani   | T (P fixa) | 900 a 948   | 8.00 a 9.76   | 677     | 0.005654          |
| Mamdani   | T (P fixa) | 950 a 1000  | 10.84 a 12.00 | 481     | 0.026620          |
| Mamdani   | T (P fixa) | 954 a 1000  | 6.24 a 7.92   | 637     | 0.004496          |
| Mamdani   | T (P fixa) | 1014 a 1016 | 5.56 a 5.56   | 1       | 0.000177          |
| Mamdani   | T (P fixa) | 1018 a 1024 | 10.44 a 10.56 | 8       | 0.001977          |
| Sugeno    | T (P fixa) | 878 a 880   | 10.36 a 10.36 | 1       | 0.000070          |
| Sugeno    | T (P fixa) | 900 a 950   | 4.00 a 5.16   | 482     | 0.029498          |
| Sugeno    | T (P fixa) | 900 a 950   | 8.00 a 9.76   | 709     | 0.009628          |
| Sugeno    | T (P fixa) | 950 a 1000  | 6.24 a 7.96   | 685     | 0.008252          |
| Sugeno    | T (P fixa) | 950 a 1000  | 10.84 a 12.00 | 482     | 0.034415          |
| Sugeno    | T (P fixa) | 1014 a 1016 | 5.56 a 5.56   | 1       | 0.000113          |
| Sugeno    | T (P fixa) | 1018 a 1024 | 10.44 a 10.48 | 4       | 0.000677          |
| Sugeno    | P (T fixa) | 1040 a 1040 | 9.00 a 9.04   | 1       | 0.000028          |
| Sugeno    | P (T fixa) | 1042 a 1042 | 8.92 a 8.96   | 1       | 0.000052          |
| Sugeno    | P (T fixa) | 1044 a 1044 | 8.76 a 8.84   | 2       | 0.000099          |

**Ativações e saída com P = 5 atm**

| T (°C)   | μ T Média   | Regra → Média-Baixa   | Regra → Média   | Regra → Média-Alta   | Sugeno (mínimo)   | Sugeno (produto)   |
|:---------|:------------|:----------------------|:----------------|:---------------------|:------------------|:-------------------|
| 900      | 0.5000      | 0.5000                | 0.1353          | 0.0000               | 1.0278            | 1.0095             |
| 925      | 0.7500      | 0.6065                | 0.1353          | 0.0000               | 1.0095            | 1.0095             |
| 950      | 1.0000      | 0.6065                | 0.1353          | 0.0000               | 1.0095            | 1.0095             |

![Cortes no patamar de temperatura](figuras/monotonicidade_cortes.png)

**Maior queda acumulada por operador, grade 81 × 81 (m³/s)**

| Sistema   | Operador "E"   | Ao aumentar T   | Ao aumentar P   | T e P juntos   |
|:----------|:---------------|:----------------|:----------------|:---------------|
| Mamdani   | Mínimo         | 0.0266          | 0.0000          | 0.0000         |
| Mamdani   | Produto        | 0.0209          | 0.0099          | 0.0000         |
| Sugeno    | Mínimo         | 0.0343          | 0.0000          | 0.0000         |
| Sugeno    | Produto        | 0.0000          | 0.0000          | 0.0000         |

### Leitura

- A base de regras é monotônica; as quedas vêm da inferência.
- Ao aumentar T há queda nos dois sistemas, de até 0,027 (Mamdani) e 0,034 m³/s (Sugeno), principalmente entre 900 e 1000 °C. Ao aumentar P, só o Sugeno cai, até 0,0001.
- Causa no patamar: com um único termo de T ativo, o mínimo só repassa a variação de μ_T às regras em que μ_P > μ_T, e a proporção entre os consequentes muda.
- O produto elimina as quedas no Sugeno, mas não no Mamdani, cuja implicação continua sendo o mínimo.
- O critério estrito do enunciado não é atendido. Avaliamos que o recuo (cerca de 1% da faixa) não inviabiliza a estimativa da vazão; é um risco para malha fechada que suponha ganho positivo em T (não simulada). O enunciado não fornece tolerância nem resolução da válvula.
- Limite: quedas mais estreitas que o passo da grade podem escapar.

## 9. Estabilidade local (ticket 08, item i)

### Método

- Perturbação de ±1% do próprio valor em T e em P, isoladas e combinadas (8 por ponto), nos 10 testes e na grade 81 × 81, com clipping nas bordas.
- Salto abrupto: mudança maior que 0,15 m³/s (5% da faixa). O limite é uma escolha nossa.
- Continuidade: pertinências mínimas conferidas e maiores variações subdivididas.
- Irregularidades: passos entre células vizinhas da matriz 10 × 10.

### Resultados

**Variação da vazão com ±1% nos testes (m³/s): Mamdani**

| Teste   | T    | P   | Base   | T −1%   | T +1%   | P −1%   | P +1%   | Pior combinada         |
|:--------|:-----|:----|:-------|:--------|:--------|:--------|:--------|:-----------------------|
| 1       | 850  | 8   | 0.9002 | +0.0000 | +0.0967 | -0.0002 | +0.0002 | +0.0970 (T +1%, P +1%) |
| 2       | 900  | 4.5 | 0.9974 | -0.1650 | -0.0084 | -0.0056 | +0.0058 | -0.1711 (T −1%, P −1%) |
| 3       | 1000 | 9   | 1.5139 | -0.0015 | +0.2053 | -0.0033 | +0.0041 | +0.2086 (T +1%, P +1%) |
| 4       | 1100 | 6   | 1.9704 | +0.0000 | +0.0000 | -0.0228 | +0.0215 | -0.0228 (T −1%, P −1%) |
| 5       | 1150 | 10  | 2.2624 | +0.0000 | +0.0000 | -0.0209 | +0.0249 | +0.0249 (T −1%, P +1%) |
| 6       | 880  | 11  | 1.6496 | -0.0706 | +0.0899 | -0.0154 | +0.0144 | +0.1080 (T +1%, P +1%) |
| 7       | 950  | 7   | 1.4914 | +0.0000 | +0.0000 | -0.0021 | +0.0017 | -0.0021 (T −1%, P −1%) |
| 8       | 1049 | 5   | 1.6166 | -0.0791 | +0.0086 | -0.0091 | +0.0099 | -0.0865 (T −1%, P −1%) |
| 9       | 1089 | 7   | 2.1512 | +0.0000 | +0.0000 | -0.0037 | +0.0030 | -0.0037 (T −1%, P −1%) |
| 10      | 1170 | 9   | 2.1720 | +0.0000 | +0.0000 | -0.0013 | +0.0017 | +0.0017 (T −1%, P +1%) |

**Variação da vazão com ±1% nos testes (m³/s): Sugeno**

| Teste   | T    | P   | Base   | T −1%   | T +1%   | P −1%   | P +1%   | Pior combinada         |
|:--------|:-----|:----|:-------|:--------|:--------|:--------|:--------|:-----------------------|
| 1       | 850  | 8   | 0.9000 | +0.0000 | +0.0561 | -0.0001 | +0.0001 | +0.0564 (T +1%, P +1%) |
| 2       | 900  | 4.5 | 0.9697 | -0.1571 | -0.0096 | -0.0042 | +0.0044 | -0.1619 (T −1%, P −1%) |
| 3       | 1000 | 9   | 1.5152 | -0.0025 | +0.2440 | -0.0036 | +0.0045 | +0.2516 (T +1%, P +1%) |
| 4       | 1100 | 6   | 2.0266 | +0.0000 | +0.0000 | -0.0234 | +0.0217 | -0.0234 (T −1%, P −1%) |
| 5       | 1150 | 10  | 2.3283 | +0.0000 | +0.0000 | -0.0261 | +0.0296 | +0.0296 (T −1%, P +1%) |
| 6       | 880  | 11  | 1.6327 | -0.0692 | +0.0830 | -0.0179 | +0.0174 | +0.1059 (T +1%, P +1%) |
| 7       | 950  | 7   | 1.4918 | +0.0000 | +0.0000 | -0.0022 | +0.0017 | -0.0022 (T −1%, P −1%) |
| 8       | 1049 | 5   | 1.6165 | -0.0899 | +0.0112 | -0.0111 | +0.0120 | -0.0967 (T −1%, P −1%) |
| 9       | 1089 | 7   | 2.1904 | +0.0000 | +0.0000 | -0.0026 | +0.0020 | -0.0026 (T −1%, P −1%) |
| 10      | 1170 | 9   | 2.2071 | +0.0000 | +0.0000 | -0.0019 | +0.0025 | +0.0025 (T −1%, P +1%) |

**Estabilidade com ±1% nas entradas (m³/s)**

| Sistema   | Pontos        | Perturbação   | Variação média   | Variação máxima   | Onde (T; P)   | Maior variação relativa (%)   | Pontos com salto (%)   |
|:----------|:--------------|:--------------|:-----------------|:------------------|:--------------|:------------------------------|:-----------------------|
| Mamdani   | 10 testes     | só T          | 0.0363           | 0.2053            | (1000; 9)     | 16.55                         | 20.00                  |
| Mamdani   | 10 testes     | só P          | 0.0086           | 0.0249            | (1150; 10)    | 1.16                          | 0.00                   |
| Mamdani   | 10 testes     | T e P juntas  | 0.0415           | 0.2086            | (1000; 9)     | 17.16                         | 20.00                  |
| Mamdani   | grade 81 × 81 | só T          | 0.0288           | 0.2771            | (1010; 5.2)   | 28.81                         | 6.36                   |
| Mamdani   | grade 81 × 81 | só P          | 0.0114           | 0.0584            | (1025; 10.5)  | 3.87                          | 0.00                   |
| Mamdani   | grade 81 × 81 | T e P juntas  | 0.0369           | 0.2889            | (1000; 5.2)   | 31.05                         | 9.08                   |
| Sugeno    | 10 testes     | só T          | 0.0361           | 0.2440            | (1000; 9)     | 16.20                         | 20.00                  |
| Sugeno    | 10 testes     | só P          | 0.0095           | 0.0296            | (1150; 10)    | 1.27                          | 0.00                   |
| Sugeno    | 10 testes     | T e P juntas  | 0.0419           | 0.2516            | (1000; 9)     | 16.70                         | 20.00                  |
| Sugeno    | grade 81 × 81 | só T          | 0.0299           | 0.3213            | (900; 10.8)   | 34.05                         | 9.48                   |
| Sugeno    | grade 81 × 81 | só P          | 0.0116           | 0.0521            | (870; 10.2)   | 4.04                          | 0.00                   |
| Sugeno    | grade 81 × 81 | T e P juntas  | 0.0381           | 0.3435            | (900; 10.9)   | 36.02                         | 11.48                  |

![Mapa de sensibilidade](figuras/sensibilidade.png)

**Maior variação de cada sistema, subdividida (m³/s)**

| Sistema   | De (T; P)   | Para (T; P)     | Δ       | Maior subpasso (100 partes)   | Maior subpasso (1000 partes)   |
|:----------|:------------|:----------------|:--------|:------------------------------|:-------------------------------|
| Mamdani   | (1000; 5.2) | (1010.0; 5.252) | +0.2889 | 0.00358                       | 0.00036                        |
| Sugeno    | (900; 10.9) | (891.0; 10.791) | -0.3435 | 0.00498                       | 0.00050                        |

**Passos entre células vizinhas da matriz 10 × 10 (m³/s)**

| Entrada   | Nós vizinhos    | Mamdani: menor   | Mamdani: maior   | Sugeno: menor   | Sugeno: maior   |
|:----------|:----------------|:-----------------|:-----------------|:----------------|:----------------|
| T         | 800.0 → 844.4   | +0.0000          | +0.0000          | +0.0000         | +0.0000         |
| T         | 844.4 → 888.9   | +0.3431          | +0.4359          | +0.3030         | +0.4182         |
| T         | 888.9 → 933.3   | +0.1719          | +0.2754          | +0.1555         | +0.3570         |
| T         | 933.3 → 977.8   | -0.0030          | +0.0018          | -0.0034         | +0.0029         |
| T         | 977.8 → 1022.2  | +0.2559          | +0.3949          | +0.2590         | +0.4410         |
| T         | 1022.2 → 1066.7 | +0.1833          | +0.3281          | +0.1923         | +0.3253         |
| T         | 1066.7 → 1111.1 | +0.0000          | +0.0000          | +0.0000         | +0.0000         |
| T         | 1111.1 → 1155.6 | +0.0000          | +0.0000          | +0.0000         | +0.0000         |
| T         | 1155.6 → 1200.0 | +0.0000          | +0.0000          | +0.0000         | +0.0000         |
| P         | 4.00 → 4.89     | +0.0791          | +0.1174          | +0.0656         | +0.0990         |
| P         | 4.89 → 5.78     | +0.2083          | +0.2759          | +0.1529         | +0.3298         |
| P         | 5.78 → 6.67     | +0.1698          | +0.2444          | +0.1941         | +0.2697         |
| P         | 6.67 → 7.56     | +0.0217          | +0.0386          | +0.0221         | +0.0532         |
| P         | 7.56 → 8.44     | +0.0031          | +0.0046          | +0.0021         | +0.0070         |
| P         | 8.44 → 9.33     | +0.0142          | +0.0370          | +0.0201         | +0.0454         |
| P         | 9.33 → 10.22    | +0.0992          | +0.2350          | +0.1448         | +0.2386         |
| P         | 10.22 → 11.11   | +0.2294          | +0.2972          | +0.2287         | +0.3298         |
| P         | 11.11 → 12.00   | +0.0636          | +0.1203          | +0.0619         | +0.1419         |

### Leitura

- Há saltos pelo critério em 9,1% dos pontos da grade no Mamdani e 11,5% no Sugeno; a maior variação é 0,29 e 0,34 m³/s.
- A temperatura é a responsável principal: perturbando só P, nenhum ponto passa do limite.
- As faixas sensíveis ficam perto de 885–905 e 995–1025 °C, com ilhas perto de 850–865 e 1030–1050 °C.
- São rampas íngremes, sem descontinuidade. A média dos máximos (item g), ao contrário, cria salto descontínuo.
- A matriz 10 × 10 tem passos desiguais e, com nós a cada 44 °C, esconde as inclinações mais fortes.
- Controle: nas faixas sensíveis, ruído no sensor de temperatura move a válvula. Filtro, limite de velocidade ou zona morta são sugestões não testadas; a malha não foi simulada.
- Limite: o resultado depende de definir 1% sobre o valor (e não sobre a faixa do universo).

## 10. Entradas fora do universo (ticket 09, item j)

### Método

- T = 780 e 1220 °C e P = 3 e 13 atm, isolados (a outra entrada em 1000 °C ou 8 atm) e combinados.
- Dois modos: sem clipping e com clipping (padrão da interface).
- Conferências: com clipping, a saída é igual à do ponto da borda; o scikit-fuzzy limita a entrada por padrão; leituras não numéricas dão `NaN`.

### Resultados

**Fora do universo, sem clipping**

| T (°C)   | P (atm)   | Maior μ(T)   | Maior μ(P)   | Maior ativação   | Mamdani           | Sugeno          |
|:---------|:----------|:-------------|:-------------|:-----------------|:------------------|:----------------|
| 780      | 8         | 0.0000       | 1.0000       | 0.0000           | erro (IndexError) | sem saída (NaN) |
| 1220     | 8         | 0.0000       | 1.0000       | 0.0000           | erro (IndexError) | sem saída (NaN) |
| 1000     | 3         | 0.5000       | 0.6065       | 0.5000           | erro (IndexError) | 0.9046          |
| 1000     | 13        | 0.5000       | 0.6065       | 0.5000           | erro (IndexError) | 2.1946          |
| 780      | 3         | 0.0000       | 0.6065       | 0.0000           | erro (IndexError) | sem saída (NaN) |
| 780      | 13        | 0.0000       | 0.6065       | 0.0000           | erro (IndexError) | sem saída (NaN) |
| 1220     | 3         | 0.0000       | 0.6065       | 0.0000           | erro (IndexError) | sem saída (NaN) |
| 1220     | 13        | 0.0000       | 0.6065       | 0.0000           | erro (IndexError) | sem saída (NaN) |

**Fora do universo, com clipping (vazão em m³/s)**

| T (°C)   | P (atm)   | T usada   | P usada   | Mamdani   | Sugeno   |
|:---------|:----------|:----------|:----------|:----------|:---------|
| 780      | 8         | 800       | 8         | 0.9002    | 0.9000   |
| 1220     | 8         | 1200      | 8         | 2.1664    | 2.1999   |
| 1000     | 3         | 1000      | 4         | 0.9464    | 0.9324   |
| 1000     | 13        | 1000      | 12        | 2.1161    | 2.1622   |
| 780      | 3         | 800       | 4         | 0.3461    | 0.3466   |
| 780      | 13        | 800       | 12        | 1.4793    | 1.4833   |
| 1220     | 3         | 1200      | 4         | 1.5264    | 1.5194   |
| 1220     | 13        | 1200      | 12        | 2.6967    | 2.7038   |

**Saturação da saída (vazão em m³/s)**

| Sistema   | Menor vazão, em (800; 4)   | Maior vazão, em (1200; 12)   | Faixa de 0 a 3 usada (%)   |
|:----------|:---------------------------|:-----------------------------|:---------------------------|
| Mamdani   | 0.3461                     | 2.6967                       | 78.4                       |
| Sugeno    | 0.3466                     | 2.7038                       | 78.6                       |

**Sugeno com pressão muito alta (T = 1000 °C)**

| P (atm)   | Termo de P dominante   | Sem clipping    | Com clipping   |
|:----------|:-----------------------|:----------------|:---------------|
| 8         | Média                  | 1.5001          | 1.5001         |
| 12        | Alta                   | 2.1622          | 2.1622         |
| 13        | Alta                   | 2.1946          | 2.1622         |
| 15        | Alta                   | 2.1988          | 2.1622         |
| 20        | Média e Alta           | 1.8500          | 2.1622         |
| 25        | Média                  | 1.5000          | 2.1622         |
| 30        | Média                  | 1.5000          | 2.1622         |
| 80        | nenhum                 | sem saída (NaN) | 2.1622         |

![Saída dentro e fora do universo](figuras/fora_do_universo.png)

### Leitura

- **Temperatura fora, sem clipping:** nenhum termo é ativado; o Sugeno fica sem saída. A pertinência cai de 1 em 800 °C para 0 em 799,9 °C.
- **Mamdani sem clipping:** o scikit-fuzzy levanta `IndexError` nos 8 casos, inclusive quando só a pressão está fora. Sem tratamento, o erro interrompe o programa.
- **Pressão fora no Sugeno sem clipping:** calcula um valor de aparência normal. Acima de 20 atm o termo Média, mais largo, domina o Alta e a vazão cai (1,50 m³/s em 25 atm, contra 2,16 em 12 atm).
- **Com clipping:** a saída é a da borda, sem travamento e sem degrau. A vazão fica entre 0,35 e 2,70 m³/s, cerca de 78% da faixa.
- **O clipping não basta:** o scikit-fuzzy limita sem avisar, e uma leitura de 0 °C produz a mesma vazão que 800 °C. A validação antes do sistema fuzzy deve limitar e sinalizar pequenas extrapolações e tratar valores muito distantes, persistentes ou não numéricos como falha de sensor, com a válvula em uma condição segura definida pelo processo. Essa sinalização não foi implementada.

## 11. Conclusão (ticket 10)

**Quadro-resumo: Mamdani contra Sugeno**

| Dimensão       | Critério                                           | Mamdani (centroide)           | Sugeno (média pond.)               |
|:---------------|:---------------------------------------------------|:------------------------------|:-----------------------------------|
| Precisão       | ERM nos 10 testes (%)                              | 29.11                         | 28.78                              |
| Precisão       | ERM sem o teste 2 (%)                              | 17.07                         | 17.44                              |
| Precisão       | Erro de interpolação 10 × 10: médio / máx. (m³/s)  | 0.0318 / 0.2129               | 0.0349 / 0.2746                    |
| Alcance        | Faixa de saída usada (m³/s; % de 0–3)              | 0.3461–2.6967 (78.4%)         | 0.3466–2.7038 (78.6%)              |
| Monotonicidade | Maior queda acumulada em T, grade 201 × 201 (m³/s) | 0.0266                        | 0.0344                             |
| Monotonicidade | Maior queda acumulada em P, grade 201 × 201 (m³/s) | 0.0000                        | 0.0001                             |
| Monotonicidade | Com operador produto, grade 81 × 81: T / P (m³/s)  | 0.0209 / 0.0099               | 0.0000 / 0.0000                    |
| Estabilidade   | ±1% em T e P: variação média / máx. (m³/s)         | 0.0369 / 0.2889               | 0.0381 / 0.3435                    |
| Estabilidade   | Pontos da grade acima de 0,15 m³/s (%)             | 9.08                          | 11.48                              |
| Robustez       | Fora do universo, sem clipping                     | erro (IndexError) nos 8 casos | NaN se T fora; cai para P > 20 atm |
| Robustez       | Fora do universo, com clipping                     | satura na borda, sem aviso    | satura na borda, sem aviso         |

### Veredito sobre o controle da válvula

- **Não serve para controle direto em malha fechada tal como especificado.** Funciona como protótipo inicial ou referência supervisória dentro da faixa nominal (800–1200 °C e 4–12 atm).
- **Ressalvas principais:** ERM elevado (29,11% e 28,78%; 17,07% e 17,44% sem o teste 2); faixa útil restrita a 78,4%–78,6% de 0 a 3 m³/s (nunca fecha nem abre totalmente); sensibilidade alta nas rampas de temperatura (9,08% e 11,48% da grade variam mais de 0,15 m³/s com ±1%, com picos de 0,29 e 0,34 m³/s); recuos não monotônicos entre 900 e 1000 °C com o operador mínimo (até 0,027 e 0,034 m³/s); e ausência de sinalização/estado seguro para falha de sensor.
- **Comparação final:** na configuração original, o Mamdani (centroide) tem leve vantagem em regularidade; caso monotonicidade estrita e menor custo computacional sejam prioridade, a melhor alternativa é o Sugeno (média ponderada) com operador produto, que eliminou todas as quedas na grade 201 × 201 mantendo ERM equivalente (28,53%).
- **Para viabilizar em campo (fora do escopo):** calibrar pertinências e consequentes com dados da planta (alcançando 0 e 3 m³/s), filtrar a temperatura e limitar taxa/zona morta na válvula, validar entradas antes do controlador fuzzy com alarme e condição segura, e simular a malha fechada.

## 12. Pendências

- Ticket 01: executar no Google Colab.
- Ticket 12: publicar o código, preencher o endereço final no slide 6 e entregar no Classroom.
