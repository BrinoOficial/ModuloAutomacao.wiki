# Bem vindo a wiki do ModuloAutomacao!

## Sobre:

Um módulo com base no franzininho para uma automação residencial simples e de baixo custo. A ideia é utilizar um controle remoto IR qualquer para poder ligar e desligar uma tomada. Com isso é possível controlar coisas como lâmpadas e ventiladores com o clicar de um botão de sua TV.

**Atenção:** Esse projeto envolve tensões de 110/220V, tenha isso em mente e tome todos os cuidados necessários. Use sempre as ferramentas adequadas!

## Passos:
O Projeto pode ser montado seguindo os passos:
1. Confecção do Circuito
2. Carregar o bootloader para a placa
3. Upload do código ".brpp" ou ".ino" para a placa alvo
4. Conectar a tomada (Com cuidado!)
5. Se divertir!

## Componentes:
- 1 x Plug tomada Fêmea
- 1 x Plug tomada Macho
- 1 x Relé 5V - 2 Posições - 125V 10A
- 2 x Botão Tátil
- 2 x Conector Borne de dois terminais
- 1 x Soquete para CI de 8 pernas
- 1 x LED 3mm
- 1 x Receptor IR
- 1 x Controle IR
- 1 x Capacitor Cerâmico 100nF 50V (104)
- 1 x Capacitor eletrolítico 10uF 35V
- 1 x Case para montar tudo (disponível para impressão 3D)
- 2 x Resistor 68Ω
- 2 x Resistor 1KΩ 
- 1 x Resistor 1K5Ω 
- 1 x Microcontrolador ARRINY85-20PU 
- 2 x Diodo Zener 3,6V 0,5W
- 1 x Diodo 1N4148
- 1 x Um pouco de fio de 2,5mm

## Passo a passo:
É recomendado que se faça o download do projeto para facilitar seu andamento!
### 1. Monte o circuito (Também disponivel para o fritzing no arquivo ControleCapacitivo.fzz)

![ControleCapacitivo.png](https://github.com/BrinoOficial/ControleCapacitivo/blob/master/Imagens/ControleCapacitivo.png)
-ControleCapacitivo.png
![ControleCapacitivo_esquematico,png](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/ControleCapacitivo_Esquem%C3%A1tico.png)
-ControleCapacitivo_Esquemático.png


Aqui está o exemplo do circuito que montamos:
![CircuitoBrino.JPG](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/CircuitoBrino.JPG)
-CircuitoBrino.JPG

### 2. Upload do código "ControleCapacitivo.brpp" ou "ControleCapacitivo.ino" para a placa alvo
Conecte sua placa Arduino ao computador e envie o código para ela. Você pode optar pelo código em Arduino (disponível na pasta "Arduino") ou em Br.ino (diponível na pasta "Brino"), ambos possuem a mesma funcionalidade. Para melhorar os resultados, os parametros "sensitivity" e "resolution" podem ser ajustados.

### 3. Teste do controle 
Para verificar se o controle está tendo o comportamento esperado, abra o arquivo "UnoJoyProcessingVisualizer.exe" na pasta "TestarControle". Esse teste pode ser efetuado apenas em sistemas Windows.
![TesteControlePrograma](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/testeControle.png)
-TesteControle.png

### 4. Troca do firmware da placa
Para que o Arduino possa ser utilizado como Joystick é necessário alterar seu firmware. Junto ao projeto estão os arquivos para a realizar a transferência de firmware do Arduino Uno para o do UnoJoy e vice versa
- Atenção, esse tutorial serve apenas para o Windows!
Para realizar a troca de firware pelo windows é necessário antes fazer download do programa FLIP desenvolvido pela ATMEL. O software pode ser baixado pelo link:
[https://www.microchip.com/developmenttools/ProductDetails.aspx?PartNO=FLIP](https://www.microchip.com/developmenttools/ProductDetails.aspx?PartNO=FLIP)

- Antes de prosseguir é necessário colocar o Arduino em modo "DFU".
Para fazer isso, basta fazer contato entre os dois pinos indicados na imagem com o Arduino conectado ao computador:
![ArduinoDFU.jpg](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/ArduinoDFU.JPG)

Após a instalação do programa execute o arquivo "TransformarEmJoystick.bat" para converter o firmware pro do Joystick.

- Caso o processo ocorra de forma correta esta mensagem deve aparece pra você:
![CMDFirmware.png](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/CMDFirmware.png)
-CMDFirmware.png

- Caso apareça a seguinte mensagem de erro acesse [correção de erros](https://github.com/BrinoOficial/ControleCapacitivo/wiki/Corre%C3%A7%C3%A3o-de-erros)
![CorrecaoDeErro1](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/CorrecaoDeErro/1.jpeg)

- Caso deseje desfazer a alterção execute o arquivo "TransformarEmArduino.bat" para converter o firware pro do Arduino.

### 5. Conectar ao emulador
Usando o cabo USB, conecte o seu Arduino ao emulador. Ele deve ser reconhecido como um Joystick normal de computador. Vale a pena lembrar que diversos emuladores permitem o mapeamento das teclas do controle.

### 6. Se divertir!
Agora basta usar seu incrível controle para jogar o jogo de sua escolha.

Aqui está como ficou o nosso controle montado:
![ControleCapacitivoBrino.jpg](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/ControleCapacitivoBrino.jpg)
-ControleCapacitivoBrino.jpg

![Funcionando.jpg](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/Funcionando.jpg)
-Funcionando.jpg



## Licença

Este projeto está sob a licença do MIT - Veja em [LICENSE.md](LICENSE.md) arquivo para mais detalhes