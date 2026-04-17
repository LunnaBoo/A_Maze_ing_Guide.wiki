A-Maze-ing é um projeto que PRECISA ser entregue completamente funcional. Não dá para pegar leve nas avaliações, dado que ele será usado em outro projeto no Rank 4, Pac-man. \
O labirinto gerado pela A-Maze-ing será usado no Pac-man, e, além disso, você não usará a **SUA** A-Maze-ing para realizar o projeto, mas sim a A-Maze-ing de **OUTRO** grupo. \
Por isso, o módulo responsável pela geração do labirinto, mazegen, precisa estar **PERFEITAMENTE** funcional.

Dito isso, vamos falar sobre o desenvolvimento. Esse projeto é dividido em **duas grandes funcionalidades**:
1. Geração do labirinto.
2. Visualização do labirinto.

É fácil cair na armadilha de pensar que a visualização pode ser deixada para depois, que é menos importante. Não é. \
Por isso, leve em consideração essa informação e **se planeje** bem. Quebre essas funcionalidades em pequenas tarefas, e então as quebre em tarefas ainda menores.

Esse guia será dividido entre as instruções gerais, logo abaixo, e páginas de instruções mais detalhadas específicas para cada parte do projeto.

# Instruções Gerais
## Etapas principais:
1. Parse config file [[1. Leitura do Config File]]
2. MazeGenerator class (O que gera o labirinto) [[2. Geração de Labirinto]]
3. Printar no terminal representação visual [[3. Visualização]]
4. Gerar o Output file output_maze.txt [[4. Codificador]]
5. Disponibilizar o mazegen como pacote reutilizável [[5. Pacote Mazegen]]

## Pontos importantes a se considerar desde o começo:
- MazeGenerator class, uma única classe que gera o labirinto, precisa 
fazer parte de um módulo standalone, que pode vir a ser importado em 
projetos futuros. 

- O módulo da MazeGenerator tem que estar disponível em um 
único arquivo apto a ser instalado posteriormente pelo pip. 
Esse pacote precisa estar localizado no root do repositorio 
git, junto com todos os elementos necessários para builda-lo. 

- O labirinto precisa ser gerado randomicamente, mas 
precisa funcionar com seed para reproduzir o mesmo labirinto 
varias vezes.

- O código precisa passar no mypy e flake8 sem erros, e ter 
docstrings nas funções e classes seguindo a PEP 257 
no estilo NumPy. 

- Precisamos entender como usar o pytest, unittest ou 
outra framework usada para testes unitários. É muito 
melhor testar o código aos poucos a medida que vai sendo 
desenvolvido do que rodar testes só no final e ter que  
refatorar tudo. 

## Arquivos que PRECISAM existir:
- Arquivo default de configuração.
- a_maze_ing.py (main)
- Makefile.
- .gitignore (Muito útil).
- output_maze.txt, output do programa.
- mazegen.tar.gz / mazegen.whl (pacote com versao final do MazeGenerator)
- Diretório mazegen - Source code usado para buildar o pacote, o arquivo acima.
- README.md.

## Ferramentas:
- Poetry (virtual environment + instalar dependências.
- MiniLibX(MLX) - Opcional para gerar o visual
- Unittest ou Pytest
- Flake8
- MyPy

## Links úteis
Maze Generation Recursive Backtracking: \
https://aryanab.medium.com/maze-generation-recursive-backtracking-5981bc5cc766 

Ultimate Guide to ANSI Escape Codes:\
https://jakob-bagterp.github.io/colorist-for-python/ansi-escape-codes/introduction/#escape-character