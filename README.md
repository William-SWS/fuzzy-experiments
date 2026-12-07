# Sistemas fuzzy para a vazão de uma caldeira

> 🚧 **Quase pronto para entrega.** O notebook (itens a–j e conclusão) e os slides (versão enxuta de 6 páginas e versão completa de 11 páginas, template UECE) estão concluídos; faltam o teste final no Google Colab e a publicação/entrega no Classroom.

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
- [x] (i) Estabilidade local
- [x] (j) Entradas fora do universo
- [x] Conclusão sobre o controle da válvula
- [x] Slides
- [ ] Teste no Google Colab

## Resultados e conclusão

- **Precisão (10 testes):** ERM de 29,11% no Mamdani e 28,78% no Sugeno (17,07% e 17,44% sem o teste 2).
- **Alcance:** vazão confinada entre 0,35 e 2,70 m³/s (78,4% e 78,6% da faixa de 0 a 3 m³/s).
- **Monotonicidade:** com o operador mínimo, a vazão recua em trechos entre 900 e 1000 °C ao aumentar $T$, até 0,027 m³/s no Mamdani e 0,034 m³/s no Sugeno. O Sugeno com operador produto elimina essas quedas.
- **Estabilidade local:** com ±1% nas entradas, a vazão muda até 0,29 m³/s no Mamdani e 0,34 m³/s no Sugeno (9,08% e 11,48% da grade acima de 0,15 m³/s), sem descontinuidade, mas com rampas íngremes de temperatura.
- **Fora do universo:** sem clipping, o Mamdani levanta `IndexError` e o Sugeno retorna `NaN` para $T$ fora da faixa (ou reduz a vazão acima de 20 atm). Com clipping, a saída satura na borda sem avisar falha de sensor.
- **Conclusão:** **não serve para controlar diretamente a válvula em malha fechada tal como especificado**; funciona como protótipo ou referência supervisória na faixa nominal, exigindo calibração, filtragem/limitação de taxa e validação prévia de sensores antes de ir a campo. Na configuração original, o Mamdani tem leve vantagem em regularidade; com operador produto, o Sugeno garante monotonicidade estrita.

O método, o quadro-resumo e os resultados completos estão em [`RELATORIO.md`](RELATORIO.md).

## Como executar

### No Google Colab

1. Abra [`notebooks/caldeira_fuzzy.ipynb`](notebooks/caldeira_fuzzy.ipynb) no Google Colab (enviando o arquivo ou abrindo diretamente pelo endereço do repositório).
2. Execute **Ambiente de execução → Executar tudo** (*Runtime → Run all*).
3. A primeira célula detecta se `scikit-fuzzy` ou `tabulate` não estão instalados e faz a instalação automática (`scikit-fuzzy==0.5.0`, `packaging`, `networkx`, `tabulate`).
4. As tabelas (`tabelas.md`) e imagens (`figuras/*.png`) são gravadas automaticamente no diretório atual do Colab. A execução completa leva cerca de 11 minutos (grade 201 × 201 do item h e mapa de perturbações do item i).

### Localmente

Desenvolvido com Python 3.14. Em Linux ou macOS, na raiz do projeto:

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/jupyter lab notebooks/caldeira_fuzzy.ipynb
```

Para executar tudo do zero, validar todos os `assert`s e salvar as saídas no próprio notebook (cerca de 11 minutos):

```bash
.venv/bin/jupyter nbconvert --to notebook --execute --inplace notebooks/caldeira_fuzzy.ipynb
```

As conferências são células com `assert`: se alguma falhar, a execução para.

## Estrutura

- [`notebooks/caldeira_fuzzy.ipynb`](notebooks/caldeira_fuzzy.ipynb): código, resultados e análises
- [`slides/`](slides/): apresentações em `.deckcraft`, `.pptx` e `.pdf` (`caldeira_fuzzy.*` com 6 slides e `caldeira_fuzzy_completa.*` com 11 slides)
- [`figuras/`](figuras/): gráficos e tabelas em PNG, gerados pelo notebook
- [`tabelas.md`](tabelas.md): tabelas em Markdown, geradas pelo notebook
- [`RELATORIO.md`](RELATORIO.md): registro do método e dos resultados
- [`tickets/`](tickets/): especificação e tarefas
- [`requirements.txt`](requirements.txt): dependências
