Para resolver o labirinto da maneira mais eficiente possível, achando o caminho mais curto, de acordo com o pedido do subject, precisaremos implementar BFS.
# Breadth-First Search
Parecido com o DFS, utilizado na geração do labirinto, o BFS também vai visitar todas as células no grid, as marcando como visitadas, e tudo mais. A diferença é que o BFS se espalha em camadas entre os níveis do grid, enquanto o DFS segue um caminho aleatorio. \
O BFS irá começar na posição do **Entry** point e percorrerá o grid até visitar a célula na posição do **Exit** point. Ao encontrar, irá realizar **backtracking** para traçar o caminho mais curto entre os dois pontos. Usa as mesmas ferramentas do DFS, mas de maneiras diferentes, e por isso funciona.

Para implementação, precisaremos de 3 métodos, um principal e dois auxliares. Os auxliares são:
1. Método que recebe uma célula atual por parâmetro, checa cada direção e retorna o **primeiro** vizinho que não tem paredes entre si e a célula atual, **está dentro dos limites do grid/labirinto** e não foi visitada. Funciona de maneira muito similar ao método auxiliar do DFS da página de [[2. Geração de Labirinto]].
2. Método que realiza o backtracking. Recebe por parâmetro um dicionário, que será variável usada no método principal para armazenar todo o caminho percorrido pelo algoritmo até encontrar o ponto alvo. Será melhor explicado adiante.

Sabendo da existência destes métodos, vamos para a implementação do algoritmo. \
Pseudo-código:
1. Loop para iterar por cada linha do labirinto, recebido por parâmetro.
   1. Loop para iterar por cada célula na coluna atual.
      1. Marcar a célula atual como não visitada. A essa altura, após o DFS, todas estariam como visitadas, então esse passo é crucial.
2. Definir variável start com a célula na coordenada do Entry point e marca-la como visitada.
3. Definir um dicionário, chamado tracking para próposito de demonstração neste guia, onde: As chaves serão **células**, objetos da classe Cell, e os valores **tuplas** de célula e string, ou None.
4. Definiremos tracking[start] como None. (Este é o único caso em que o valor será None, e é como saberemos que estamos no começo. As chaves desse dicionário serão **próxima célula**, apesar de nesse caso start ser a primeira, e o valor seria a **célula anterior**, nesse caso None, já que não tem células anteriores a start. Dessa maneira, teremos mapeamento de todo o caminho percorrido pelo algoritmo.
5. Definimos uma **deque**, esta variável será nossa **queue**, uma **fila**, **First-In-First-Out**. Nós iremos adicionar células a esta fila a cada iteração do loop a seguir até que a posição alvo, Exit, seja encontrada.
6. Enquanto existirem itens na **fila**:
   1. Definimos o primeiro item da fila como uma variável de célula atual.
   2. Se a coordenada da célula atual for igual a coordenada de Exit point:
      1. Retornamos nosso método de backtracking, passando **tracking**, que é nosso dicionário, e a célula atual como parâmetro.
   3. Definimos em variáveis as posições **x** e **y** da célula atual, chamaremos de cx e cy, por exemplo.
   4. Definimos uma variável para a célula vizinha igual ao retorno do nosso método que encontra o vizinho mais pŕoximo.
   5. Enquanto essa variável não for None: (Este loop irá iterar por todos os vizinhos que encontrar).
      1. Chamamos novamente nosso método de encontrar vizinhos e o colocamos na mesma variável.
      2. Fazemos unpacking da **direção**, **x** e **y** referentes ao vizinho. Lembrando, este método retorna uma tupla de str, primeira letra da direção para qual o vizinho está em relação a célula atual, e sua coordenada. Chamaremos **x** e **y** da célula vizinha como **nx** e **ny**.
      3. Com as posições do vizinho no labirinto, declaramos uma variável para a célula vizinha, o objeto.
      4. Marcamos vizinho como **visitado**.
      5. Adicionamos ao dicionário a célula vizinha como chave e uma tupla contendo a **célula atual** e a **direção** como valor.
      6. Adicionamos a célula vizinha à **fila**.
7. Retornamos uma lista vazia. (Essa linha só irá executar caso a fila se esvazie e a posição alvo não seja encontrada. Ou seja, isso só acontece caso algum erro seja cometido na validação do labirinto, fazendo com que o ponto Exit não esteja numa coordenada válida).

## Sobre o backtracking
O método de backtracking será o responsável por de fato retornar o caminho entre Entry e Exit, então é importante prestar atenção ao seu tipo de retorno. Esse caminho será utilizado não apenas na [[3. Visualização]], mas também no [[4. Codificador]]. \
E para o codificador funcionar, precisamos das direções a serem seguidas no labirinto para ir do Entry ao Exit point. Enquanto para a visualização precisamos das posições das células que fazem parte do caminho. \
Por isso, é importante ser inteligente quanto a implementação de tudo nesta página. Da maneira que descrevi até então, você deverá conseguir as direções e a lista de posições das células, ou nesse caso o objeto inteiro. Dessa forma, você resolve o problema da visualização e do codificador de uma vez. \
Minha recomendação é que o método de backtracking retorne o caminho em forma de uma **lista de tuplas**, tuplas que contenham Cell e str. Cell, sendo o objeto, uma das células que fazem parte do caminho, e str a direção.

De resto, não tem muito mistério nesse método, é só percorrer o seu dicionário célula a célula, em outras palavras, posição a posição, até chegar no start, que será None, e então retornar tudo. \
É importante mencionar que o resultado estará na **ordem contrária**, já que iremos percorrer o caminho do Exit para o Entry, refazendo os passos. Não se esqueça desse fato, evite bugs bobos.