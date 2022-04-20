# Biblioteca: Infrared.hpp
Essa biblioteca facilita o controlamento de qualuqer sensor infravermelho, desde qie seu input seja um UNICO pino alalogico.
## Usando a biblioteca

Primeiramente, faça o download do arquivo Infrared.hpp neste [link](https://github.com/joao0606almeida/OBR2022/releases/tag/v0.2-alpha)

Agora, inclua ele no seu programa com `#include "Path/To/File/Infrared.hpp"` lembrando de substituir "path/to/file" com o caminho para o arquivo a partir de seu arquivo .ino.

### Definindo um sensor:

Essa biblioteca gerencia diferentes pontes por meio da classe `InfraredSensor`. Para utilizar sua ponte h, e necessario que voce primeiro a defina da seguinte forma:

`InfraredSensor *nomeDoSeuSensor = new InfraredSensor(pino)`

onde `nomeDaSuaPonte` pode ser um nome qualquer e `pino` e o pino de input desse sensor.

### Cores:

Para simplificar o processo de programacao, a interface `Color` foi criada. `Color` e utilizada para definir que cor um sensor esta vendo,
sem ter que se precupar com diferencas de leitura de cada sensor, `Color::WHITE` e branco em todos.

Existem 3 tipos de cor:

`Color::WHITE` - Branco.

`Color::GREEN` - Verde.

`Color::BLACK` - Preto.

### Usando o sensor:

Seu sensor tem as seguintes funcoes:

`calibrateWhite()` - Calibra o branco para o input atual.

`calibrateGreen()` - Calibra o verde para o input atual.

`read()` - Retorna um de 3 tipos de cor, `Color::WHITE`, `Color::GREEN` ou `Color::BLACK`.

**NOTA:** Caso seu programa NUNCA mais for utilizar um sensor, lembre-se de executar

`delete nomeDoSeuSensor;`
