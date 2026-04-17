Você deve ter uma pasta chamada mazegen. Dentro dela:

- Deve existir um arquivo __init__.py, que indica ao Python que essa pasta é um pacote.
- Devem existir apenas os arquivos fonte necessários para o funcionamento do seu MazeGenerator.


O subject não é claro, mas vocês podem quebrar o mazegen em vários arquivos, no nosso caso utilizamos apenas dois:
- Cell.py
- MazeGenerator.py


Após finalizar o desenvolvimento, use o comando `python3 -m build` para gerar uma distribuição do pacote.

Esse comando utiliza o arquivo pyproject.toml para configurar o processo de build e cria um diretório chamado dist/. Dentro dele serão gerados arquivos como:
- .tar.gz (source distribution)
- .whl (wheel)


Você pode escolher qual deles deseja disponibilizar no seu repositório. É importante que deixem o arquivo escolhido no ROOT do repositório quando subirem para vogsphere.

É importante destacar que, sempre que você alterar o código fonte, é necessário executar o build novamente. Caso contrário, os arquivos em dist/ continuarão com a versão antiga do pacote.

Uma boa analogia é com linguagens compiladas, como C: alterar o código sem recompilar não atualiza o executável gerado