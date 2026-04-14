Antes de ler, mantenha em mente que sempre que me referir a "célula" me refiro a um "quadrado" do grid/labirinto, mas também a um OBJETO da classe Cell, que será usada para representar cada célula do labirinto. A classe Cell é importante para essa implementação e guarda atributos como: sua posição no grid/labirinto, se foi visitada ou não, e paredes para todas as direções marcadas como abertas ou fechadas.

# Etapas
1. Gerar o grid.
2. Marcar bordas e 42 central como visitadas (quando aplicável).
3. A partir disso, gerar o labirinto com o algoritmo escolhido.
4. Retornar o output com os dados do labirinto

### 1. Gerar o grid
Será usado o método generate_grid da classe MazeGenerator para gerar o grid usando a classe Cell, que
representará cada célula do grid. Todas as células serão criadas com suas paredes fechadas em todas as
direções e marcadas como NÃO VISITADAs.

### 2. Marcar bordas e 42 central como visitadas
Precisamos evitar que o algoritmo de geração do labirinto saia dos limites do grid. 
Para isso, iremos adicionar uma camada externa ao labirinto e marcar todas suas células como VISITADA.
No código, será necessário se certificar de que a altura e comprimento do labirinto sejam impares.

### 3. Gerar o labirinto
Será aplicado ao grid o algoritmo de Recursive Backtracking que irá abrir caminho por ele e definir
todos os corredores do nosso labirinto. Ao final, quando todas as células dentro do grid
estiverem VISITADAs, teremos o labirinto completo.

### 4. Retorno dos dados
Retornar uma matriz bidimensional grid[y][x], na qual cada posição contém uma instância do objeto Cell, representando uma célula do labirinto.

# Sobre a estrutura do grid, que posteriormente se tornará labirinto:

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/e070bd4c-45ad-4363-a2f1-666d838a7353" /> \
Essa é representação visual do nosso grid. Os caracteres brancos representam as paredes, e os em azul escuro as células. Também temos os rosa, que são o Entry point, nesse caso coordenada 0.0, e Exit point, 9.9, num grid de 10x10. Mas, vamos ignorar o Entry e Exit points por enquanto.

As células do grid são armazenadas numa matriz bidimensional, que chamei de grid. Cada célula guarda os dados referentes as paredes ao seu redor. Por isso, é importante que caso a célula na posição 0.0 tenha a parede Leste/East fechada, a célula na posição 0.1, diretamente a sua direita, tenha sua parede Oeste/West fechada. \
Caso contrário, teremos um conflito onde a célula em grid[0][0] diz que a parede em questão não existe, e a célula em grid[0][1] diz que sim, existe. Não queremos paredes de Schrödinger em nosso labirinto. Por isso, ao implementar o algoritmo responsável pela geração de labirinto, devemos tomar cuidado.

Dito isso, o mais importante é entender que este grid funciona tal qual um plano cartesiano. Cada célula representa uma posição, uma coordenada (x, y). Então um labirinto de WIDTH=10 e HEIGHT=10 significa que teremos 10 células de altura e 10 células de largura. As paredes não contam nessa matemática, elas existem entre as células.