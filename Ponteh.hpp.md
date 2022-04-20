# Biblioteca: Ponteh.hpp

Essa biblioteca facilita o controlamento da ponteh modelo L298N, servindo como uma abstracao para os inputs definidos na [data sheet](https://www.sparkfun.com/datasheets/Robotics/L298_H_Bridge.pdf). Funcionamento com outros modelos e comportamento nao intencional, e pode vim a parar a qualquer momento. 
## Usando a biblioteca

Primeiramente, faça o download do arquivo Ponteh.hpp neste [link](https://github.com/joao0606almeida/OBR2022/releases/tag/v0.2-alpha)

Agora, inclua ele no seu programa com `#include "Path/To/File/Ponteh.hpp"` lembrando de substituir "path/to/file" com o caminho para o arquivo a partir de seu arquivo .ino.

### Definindo uma ponteh:

Essa biblioteca gerencia diferentes pontes por meio da classe `Ponteh`. Para utilizar sua ponte h, e necessario que voce primeiro a defina da seguinte forma:

`Ponteh *nomeDaSuaPonte = new Ponteh(pino1,pino2,pino3,pino4,pinoA,pinoB)`

onde `nomeDaSuaPonte` pode ser um nome qualquer e os pinos sao os pinos que voce esta utilizando para I1, I2, I3, I4, ENA e ENB, respectivamente, na sua ponteh.

### Usando a ponteh:

Sua ponteH possui 6 diferentes funcoes que voce pode chamar:

`setSpeed(int speed)` - define a velocidade para TODOS os motores (`speed` deve ser um numero inteiro entre 0 e 255)

`setSpeedRightSide(int speed)` - define a velocidade para os motores do lado DIREITO (aka lado ENB)(`speed` deve ser um numero inteiro entre 0 e 255) 

`setSpeedLeftSide(int speed)` - define a velocidade para os motores do lado ESQUERDO (aka lado ENA)(`speed` deve ser um numero inteiro entre 0 e 255) 

`foward()` - ativa os motores para frente.

`right()` - executa uma curva para direita.

`left()` - executa uma curva para a esquerda.

**NOTA:** Caso deseje parar, sete a velocidade para 0. 

**NOTA:** `right()` e `left()` utilizam as curvas da propria ponteh. Caso necessite de uma curva costumizada, utilize as funcoes `setSpeedLeftSide(int speed)` e `setSpeedRightSide(int speed)` para contrui-la.

Para chamar uma das funcoes acima, utilize `nomeDaSuaPonte->funcao(parametro)` onde `funcao(parametro)` eh a funcao que vc quer, e o parameteo que ela recebe (que pode ser nada) e `nomeDaSuaPonte` e a ponte que definimos ateriormente

**NOTA:** Caso seu programa NUNCA mais for utilizar uma ponteh, lembre-se de executar

`delete nomeDaSuaPonte;`
