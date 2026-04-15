Antes de tudo, precisamos ler o arquivo de configuração, um .txt. Está é a primeira etapa do desenvolvimento. \
O que precisamos fazer:
1. Ler o config.txt, checar se é um arquivo válido e retornar um dict[str, str].
2. Receber o output anterior e converter todos os valores para seus respectivos tipos de dados.

Na primeira etapa, a validação feita será para ter certeza que o arquivo .txt contém todas as chaves mandatórias e que respeita o padrão KEY=VALUE. Então, retorna um dicionário com as chaves e valores extraídos. \
Na segunda etapa, convertemos os valores de cada chave, que até então são todos strings. Por exemplo, o valor de WIDTH deve deixar de ser um str e se tornar um int, assim como o valor de PERFECT deve ser um bool.

Agora, com todos os dados do arquivo .txt de configuração armazenados corretamente num dicionário, podemos passar isso como parâmetro para a classe/método responsável pela geração de labirinto (e para qualquer outra que necessite dos dados).

[[Geração de Labirinto]]