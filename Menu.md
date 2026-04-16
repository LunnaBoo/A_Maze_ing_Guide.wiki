O menu deverá ser basicamente um loop infinito com um switch dentro, ou ifs e elifs. A única condição de parada desse loop deve ser a opção 4 e a exceção KeyboardInterrupt, quando o usuario inputar 4, você deve parar o programa. 
Você deve começar a variável de controle do loop com 1, para que assim que entre naquele bloco de código ele já caia na 
opção 1 do switch e gere um labirinto assim que rodar o programa. 

# Lógica utilizada
1. Loop infinito
2. Executa o bloco de código da opção inputada pelo usuário (se o input for válido)
3. Recebe novo input e tenta converter para inteiro, se for válido, executa a funcionalidade escolhida se não, acusa o erro para o usuario e pede um novo input  
