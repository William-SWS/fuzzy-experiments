# Sistemas fuzzy para a vazão de uma caldeira

> 🚧 **Em desenvolvimento.** O trabalho ainda não está concluído: faltam itens da avaliação, a conclusão e os slides. Os resultados podem mudar.

Trabalho acadêmico de sistemas fuzzy. A partir da **temperatura** (800 a 1200 °C) e da **pressão** (4 a 12 atm), estima a **vazão** de saída de uma caldeira (0 a 3 m³/s) e avalia se esse mapeamento serve para controlar a válvula.

## Sistemas

- **Mamdani** (scikit-fuzzy): "E" e implicação pelo mínimo, agregação pelo máximo e defuzzificação por centroide.
- **Takagi-Sugeno de ordem zero** (NumPy): "E" pelo mínimo, consequentes constantes e média ponderada.

Os dois usam as mesmas funções de pertinência de entrada e a mesma base de 9 regras. Os parâmetros do enunciado não são ajustados para reduzir o erro.

## Andamento

- [x] (a, b) Testes do enunciado e Erro Relativo Médio
- [x] (c) Superfícies de saída
- [x] (d, e) Matriz 10 × 10 e interpolação
- [x] (f) Operadores alternativos para o "E"
- [x] (g) Métodos de defuzzificação
- [x] (h) Monotonicidade
- [ ] (i) Estabilidade local
- [ ] (j) Entradas fora do universo
- [ ] Conclusão sobre o controle da válvula
- [ ] Slides
- [ ] Teste no Google Colab

## Resultados parciais

- **Erro Relativo Médio nos 10 testes:** 29,11% no Mamdani e 28,78% no Sugeno, praticamente um empate.
- **Monotonicidade:** com o operador mínimo, a vazão recua em alguns trechos quando a temperatura aumenta, até 0,027 m³/s no Mamdani e 0,034 m³/s no Sugeno.

O método e os resultados completos estão em [`RELATORIO.md`](RELATORIO.md).

## Como executar

Desenvolvido com Python 3.14. Em Linux ou macOS, na raiz do projeto:

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/jupyter lab notebooks/caldeira_fuzzy.ipynb
```

Para executar tudo do zero e salvar as saídas no próprio notebook (cerca de 7 minutos):

```bash
.venv/bin/jupyter nbconvert --to notebook --execute --inplace notebooks/caldeira_fuzzy.ipynb
```

As conferências são células com `assert`: se alguma falhar, a execução para.

## Estrutura

- [`notebooks/caldeira_fuzzy.ipynb`](notebooks/caldeira_fuzzy.ipynb): código, resultados e análises
- [`figuras/`](figuras/): gráficos e tabelas em PNG, gerados pelo notebook
- [`tabelas.md`](tabelas.md): tabelas em Markdown, geradas pelo notebook
- [`RELATORIO.md`](RELATORIO.md): registro do método e dos resultados
- [`tickets/`](tickets/): especificação e tarefas
- [`requirements.txt`](requirements.txt): dependências
