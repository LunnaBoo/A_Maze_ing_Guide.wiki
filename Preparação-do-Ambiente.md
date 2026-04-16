Nós não utilizamos nenhum lib externa além das dependências necessárias para o make lint funcionar (flake8 e mypy).

Git ignore:
	.gitignore para não subir artefatos do python, "__pycache__" e outras coisas que você julgar útil ignorar como por exemplo a própria venv.


Organização de pastas:

	/mazegen/:
		você deve ter uma pasta chamada "mazegen", dentro dela haverá um __init__.py que serve para dizer ao python que aquela pasta é um pacote python, e haverá SOMENTE os arquivos fontes necessários para o seu MazeGenerator funcionar. Recomendamos seguir uma estrutura com os arquivos do MazeGenerator dentro dessa pasta desde o inicio para no futuro não perderem tempo reorganizando isso. Esse pacote, posteriormente virá a ser buildado e vocês deverão disponbilizar a versão buildada (.whl ou .tar) no root do repositório.

	/src/:
		No nosso caso, utilizamos uma pasta chamada source para armazenar todos os outros arquivos necessários para o projeto. Também a fizemos ser um pacote com o __init__.py facilitando a importação das classes e funções guardadas ali.

	/a_maze_ing.py:
		Essa seria a main do projeto, o arquivo que você roda inicialmente com o config.txt e ele chama tudo e faz funcionar.


Makefile:

Na preparação do makefile, você deve ter em mente que não é obrigatório o uso de venv (ambientes virtuais) porém
nós recomendamos fortemente o uso deles, visto que disponibilizaremos nosso MazeGenerator para você usar como base no desenvolvimento da parte gráfica do projeto e não perder tempo esperando o seu MazeGenerator ficar pronto. É importante você instalar nosso mazegen.whl numa venv para não comprometer a instalação principal do python na sua maquina. 

O Makefile deve seguir as regras que estão no subject:
install, run, debug, clean e lint, são mandatórios e você deve tê-las funcionais no seu makefile. 

Quando você roda o makefile, ele NÃO sabe que esta em uma venv, então você deve garantir que ele sempre
vai entrar em uma venv se houver e executar o comando passado, se não ele cria uma venv, instala as dependências e finalmente executa o comando passado.

Recomendo começar pelo install, que basicamente deve criar um ambiente virtual, entrar nele e instalar as dependências do projeto que estarão no pyproject.toml ou no requirements.txt. Se optar pelo uso do pyproject.toml com poetry, garanta que ao rodar o make install, o script instalara o poetry dentro da venv. Garanta que as versões do python e nome do pacote estejam corretas no pyproject.toml, pois o make install vai falhar se esse arquivo não estiver de acordo.

Depois você pode fazer os outros comandos, que eu recomendo ir direto para o lint que é o que você mais vai usar,
para verificar o Flake8 e o Mypy com as flags mencionadas no subject.