# Biblioteca: Ultrassom.hpp

Essa biblioteca facilita o controlamento de sensores ultrassonicos HC-SR04, servindo como uma abstracao para os inputs definidos na [data sheet](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf). Funcionamento com outros modelos e comportamento nao intencional, e pode vim a parar a qualquer momento. 
## Usando a biblioteca

Primeiramente, faça o download do arquivo Ultrassom.hpp neste [link](https://github.com/joao0606almeida/OBR2022/releases/tag/v0.2-alpha)

Agora, inclua ele no seu programa com `#include "Path/To/File/Ultrassom.hpp"` lembrando de substituir "path/to/file" com o caminho para o arquivo a partir de seu arquivo .ino.

### Definindo um sensor:

Essa biblioteca gerencia diferentes pontes por meio da classe `Sensor`. Para utilizar seu HC-SR04, e necessario que voce primeiro o defina da seguinte forma:

`UltrassonicSensor *nomeDoSeuSensor = new UltrassonicSensor(Trigger, Echo)`

onde `nomeDoSeuSensor` pode ser um nome qualquer e `Trigger` e `Echo` saos respectivamente os inteiros que representam os pinos trigger e echo.

### Usando o Sensor:

Utilize a seguinte forma para obter a distancia medida pelo sensor (float, em centimetros):
`nomeDoSeuSensor->read();`

voce tambem pode obter os pinos de um dado sensor com `getEcho()` e `getTrigger()`. Essas funcoes retornam um `byte` e devem ser chamados da mesma forma que `read()`

**NOTA:** Caso seu programa NUNCA mais for usar um sensor, nao esqueca de executar:

`delete nomeDoSeSensor;`