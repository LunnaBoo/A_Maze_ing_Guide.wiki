### 6. Gerar o output_maze.txt
Implementar um interpretador que percorra a matriz, que contem o labirinto, célula por célula e lendo as informações de paredes de cada Cell.

Esses dados devem ser:

- Convertidos para formato binário
- Posteriormente convertidos para hexadecimal
- Gravados no arquivo output_maze.txt

Após isso:
- Inserir três quebras de linha
- Escrever as coordenadas do ponto de entrada no formato x,y
- Escrever as coordenadas do ponto de saída no formato x,y

Em seguida:
- Inserir mais uma quebra de linha
- Escrever o caminho do Entry point até Exit point no formato de direções, onde cada letra representa um movimento naquela direção, por exemplo:
  NSEWNSWNSEW \
  Onde:
    - N = North (Norte)
    - S = South (Sul)
    - W = West (Oeste)
    - E = East (Leste)