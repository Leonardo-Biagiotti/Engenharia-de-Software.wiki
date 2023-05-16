# Modelo de Domínio
![image](https://github.com/Leonardo-Biagiotti/Engenharia-de-Software/assets/83614505/cebf029f-78dd-460a-959e-ebdc337593b1)


# Especificação de Caso de Uso - Cenário Jogar

|Identificador|UC001|
| :---| :---|
|Nome|Jogar|
|Atores|Jogador|
|Sumário|Jogador inicia um jogo |
|Pré-Condições|O jogo está iniciado, categoria já selecionda|
|Pós-Condições|O sistema checa se a palavra inserida é uma palavra correta e registra a tentativa no desempenho do jogador considerando tempo, acertos e erros|

# Fluxo principal
| Ações do Ator | Ações do Sistema |
| :--- | :--- |
|1. O jogador inicia o jogo.||
||2. O sistema seleciona uma palavra secreta a partir de uma lista pré-definida.|
||3. O sistema exibe a interface do jogo, mostrando as informações relevantes, como as letras já tentadas e os resultados obtidos até o momento.|
||4. O sistema informa ao jogador o número de tentativas restantes disponíveis.|
|5. O jogador digita uma palavra como tentativa de adivinhar a palavra secreta.||
||6. O sistema verifica se a palavra inserida pelo jogador é válida.|
||7. O sistema verifica se a palavra inserida corresponde à palavra secreta.|
||8. O sistema fornece feedback ao jogador: Se a tentativa corresponder à palavra secreta, o sistema exibe uma mensagem de vitória e encerra o jogo. Se a tentativa não corresponder à palavra secreta, o sistema exibe quais letras estão corretas e em que posições, atualiza as letras já tentadas e decrementa o número de tentativas restantes.|
||9. O sistema verifica se o jogador ainda tem tentativas restantes: Se o jogador ainda tiver tentativas restantes, o sistema retorna ao passo 4 para que o jogador possa fazer uma nova tentativa. Se o jogador não tiver mais tentativas restantes, o sistema exibe uma mensagem de derrota, revela a palavra secreta e encerra o jogo.|

# Fluxo Alternativo – A palavra inserida pelo jogador é inválida
| Ações do Ator | Ações do Sistema |
|:---|:---|
|1. O jogador digita uma palavra inválida.||
||2. O sistema exibe uma mensagem de erro informando ao jogador que a palavra fornecida é inválida (tamanho incorreto, caracteres inválidos, etc.).|
||3. O sistema retorna ao passo 5 do fluxo principal para que o jogador possa tentar novamente.|

# Fluxo Alternativo – A palavra inserida pelo jogador já foi tentada anteriormente
| Ações do Ator | Ações do Sistema |
|:---|:---|
|1. O jogador digita uma palavra já inserida anteriormente.||
||2. O sistema exibe uma mensagem informando ao jogador que essa palavra já foi tentada.|
||3. O sistema retorna ao passo 1 para que o jogador possa tentar novamente.|
||4. O sistema volta ao passo 4 do fluxo principal.|

# Diagrama de Sequência
![image](https://github.com/Leonardo-Biagiotti/Engenharia-de-Software/assets/83614505/45ddc46d-e04b-4dad-b3f6-109fc66dea7f)
