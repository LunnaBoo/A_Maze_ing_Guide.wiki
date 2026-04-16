Implementar um interpretador que percorra a matriz, que contem o labirinto, célula por célula e lendo as informações de paredes de cada Cell.

Esses dados devem ser:

- Convertidos para formato binário
- Posteriormente convertidos para hexadecimal
- Gravados no arquivo output_maze.txt

De acordo com o subject, devemos converter cada célula para sua representação hexadecimal. Antes de fazer isso devemos ativar os bits certos para cada célula. 

O LSB (Least significant bit), representa o north, seguido de east, south e west. 

A "indexação" acontece da DIREITA para a ESQUERDA.

[west], [south], [east], [north]
   3       2        1       0
   8       4        2       1

O 8, 4, 2 e 1 são os "índices" que você vai usar de fato no código. Por que esses valores? Porque binário nada mais é do que potência de 2. Ou seja, (2^0 = 1), (2^1 = 2), (2^2 = 4), (2^3 = 8).

O que temos que fazer basicamente é: \
	Iniciar uma variável integer em 0 para que sua representação binária seja: 0000 \
	Ler os dados da célula e para cada parede e ligar o bit na posição correta. \
	Se parede north for True, deve ligar o bit do index 0(1), \
	e a representação binária passaria a ser: 0001 e em decimal: 1 \
	A função verifica todas as células, então se east for False, o bit do index 1(2) \
	deve permanecer desligado. \
	Se a parede south for True, deve ligar o bit do index 2(4), \
	representação binária 0101, decimal: 5. \
	Por fim se west for True, ligar bit do index 3(8), \
	representação binária 1101, decimal: 13.
	
Ao final, depois de ler todas as paredes da célula e ativar os bits de acordo, teremos um número inteiro
nesse caso: 13. 
	
Hexadecimal é base 16, vai de 0 a 15, 0-9, A-F.
Como nós só temos 4 bits, o máximo seria 1111 = 15. Por isso encaixa perfeitamente em 1 digito
hexadecimal.

Devemos converte-lo para sua representação hexadecimal. Uma maneira simples de converter para hexadecimal é 
interpretando que, o número retornado pela mascara de bits é o "índice" de uma lista de caracteres 	hexadecimal. Ou seja dessa listagem hexadecimal: 0-9, A-F eu preciso do indice 
13 que no caso seria a letra D. 
Isso funciona porque a mascara de bits só vai retornar inteiros de 0 a 15, claro se feita corretamente.

Os dados são representados em hexadecimal, porque cada célula é um "quadrado" com 4 paredes e cada parede tem dois estados possívels, então 2^4 = 16 configurações de paredes fechadas ou abertas. Traduzindo-se perfeitamente para o intervalo hexadecimal 0 a F.