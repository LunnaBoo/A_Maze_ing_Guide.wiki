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

# Sobre a estrutura do grid, que posteriormente se tornará labirinto

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/e070bd4c-45ad-4363-a2f1-666d838a7353" /> \
Essa é representação visual do nosso grid. Os caracteres brancos representam as paredes, e os em azul escuro as células. Também temos os rosa, que são o Entry point, nesse caso coordenada 0.0, e Exit point, 9.9, num grid de 10x10. Mas, vamos ignorar o Entry e Exit points por enquanto.

As células do grid são armazenadas numa matriz bidimensional, que chamei de grid. Cada célula guarda os dados referentes as paredes ao seu redor. Por isso, é importante que caso a célula na posição 0.0 tenha a parede Leste/East fechada, a célula na posição 0.1, diretamente a sua direita, tenha sua parede Oeste/West fechada. \
Caso contrário, teremos um conflito onde a célula em grid[0][0] diz que a parede em questão não existe, e a célula em grid[0][1] diz que sim, existe. Não queremos paredes de Schrödinger em nosso labirinto. Por isso, ao implementar o algoritmo responsável pela geração de labirinto, devemos tomar cuidado.

Dito isso, o mais importante é entender que este grid funciona tal qual um plano cartesiano. Cada célula representa uma posição, uma coordenada (x, y). Então um labirinto de WIDTH=10 e HEIGHT=10 significa que teremos 10 células de altura e 10 células de largura. As paredes não contam nessa matemática, elas existem entre as células.

Algo importante de se levar em consideração é que nosso grid, nos moldes que descrevi, é acessado através de [y][x] ao invés de [x][y]. Então, se quero acessar a célula na posição 2.4, x=2, y=4, preciso escrever grid[4][2], ou grid[y][x]. Caso isso pareça confuso, pesquise mais detalhes sobre essa estrutura de dados e tudo ficará mais claro.

Perceba, o grid final, retornado por este método de geração de grid, não pode ser como o do print acima. \
O grid final, que será passado ao método de geração de labirinto, deve se parecer com isto:
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/64aa87b4-a760-40f1-b893-55a41b361ba7" /> \
O grid **precisa** ter o padrão 42 em seu centro. Caso não tenha espaço o suficiente no grid para coloca-lo, deve-se retornar erro. Ignorando os Entry e Exit points por enquanto, afinal, eles não são relevantes para a geração do grid. \
Note também que em labirintos com números pares o padrão 42 será colocado ou 1 para esquerda ou 1 para direita. Nesse caso, não é possível coloca-lo perfeitamente no meio. Por isso, é aceitável que ele fique do jeito que está no print.

# Sobre a geração de labirinto em si
Tudo que nosso algortimo fará será:
1. Receber o grid gerado pelo método responsável por gerar o grid.
2. Abrir as paredes do grid de maneira a formar um labirinto.

A seguir, falarei sobre o algoritmo de DFS, ou Depth-first-search. Mesmo que decida usar outro, a leitura ainda pode ser útil para aprofundar o entendimento a respeito da funcionalidade.

# Deph-first-search Algorithm
Esse algoritmo é utilizado para atravessar, ou procurar em, estruturas de dados como árvores e grafos. Ele começa num nó inicial e não para enquanto não atravessar a estrutura inteira. Ele avança para um dos nós vizinhos ao inicial, o marca como visitado, e então para o nó vizinho deste nó atual, e assim vai até chegar em um nó que esteja cercado por nós já visitados. \
A regra é que não é permitido visitar o mesmo nó duas vezes, então, nesse caso, o DFS usa backtracking, ele refaz seus passos. Volta ao nó anterior, checa se tem vizinhos não visitados, se não, volta mais uma vez até retornar a uma posição que tenha algum vizinho não visitado.

Pense no DFS como a cobrinha do jogo da cobrinha, Snake Game, mas ao invés de se mover ela apenas cresce, se expande a partir do ponto de partida. Ela começa andando pelo mapa até eventualmente se enfiar em si mesma, mas quando isso acontece ela retorna até a última posição em que ainda havia saída e segue o jogo até preencher o mapa inteiro.

### Etapas para Implementação:
1. Escolher a célula inicial.
2. Marca-la como visitada.
3. Colocar na stack.
4. While loop: Enquanto stack não estiver vazia:
   1. célula_atual = topo da stack.
   2. Pegar células NÃO VISITADAS vizinhas a atual.
   3. Se existir alguma vizinha:
      1. Escolher uma vizinha aleatoriamente.
      2. Remover paredes entre atual e vizinha.
      3. Marcar vizinha como visitada.
      4. Empilhar vizinha. Adicione-a a stack.
   4. Se não existir nenhuma vizinha:
      1. Desempilhar. Remova o último item da stack.

Ou seja, o grid, que antes do algoritmo agir tinha apenas células **não visitadas** (exceto pelo 42 central), agora tem **todas** as células marcadas como **visitadas**.

Após nosso método de geração de labirinto, algo assim será o resultado:
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/967c0c02-b5d5-4be4-ae1a-f33a435022bf" /> \
Com isso, temos um labirinto **perfeito**. Muita atenção, ainda não somos capazes de gerar labirintos imperfeitos. Este algoritmo é capaz de gerar apenas labirintos perfeitos, com um único caminho entre Entry e Exit points.