# Etapas:
1. Parse config file
2. MazeGenerator class (O que gera o labirinto) 
3. Validação das regras estruturais do labirinto 
4. Gerar o Output file output_maze.txt 
5. Printar no terminal representação visual 
6. Disponibilizar o mazegen como pacote reutilizável 

# Pontos importantes a se considerar desde o começo:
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
