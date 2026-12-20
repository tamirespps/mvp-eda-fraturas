# MVP — Fraturas no poço geotérmico Utah FORGE 16A(78)-32

Análise exploratória e pré-processamento de fraturas interpretadas em imagem FMI.

## Estrutura
- `MVP_Fraturas_FORGE_16A.ipynb`: relatório (código, resultados e decisões)
- `dados/`: fraturas (`.xlsx`), trajetória (`.xlsx`), perfis (`.las`: gama espectral e TCOM) e interpretação original dos dips (`.las`)

## Como executar
1. No Colab, preencha `URL_BASE` na célula de carga com a URL raw da pasta `dados/` deste repositório.
2. Execute todas as células na ordem. Não há operações aleatórias.

Dependências testadas: Python 3.10.1, pandas 2.3.3, numpy 2.2.6, matplotlib 3.10.9 e openpyxl 3.1.5. O notebook imprime as versões usadas na execução.

## Dados e licença
Fonte: Geothermal Data Repository, submissões [1595](https://gdr.openei.org/submissions/1595),
[1283](https://gdr.openei.org/submissions/1283) e [1292](https://gdr.openei.org/submissions/1292).
Os arquivos foram renomeados. A licença de cada submissão está na respectiva página.
