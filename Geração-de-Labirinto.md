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
Retornar uma matriz bidimensional grid[x][y], na qual cada posição contém uma instância do objeto Cell, representando uma célula do labirinto.