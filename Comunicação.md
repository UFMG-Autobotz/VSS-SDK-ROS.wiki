A comunicação entre os módulos é feita via [ROS](http://www.ros.org/). A comunicação utiliza mensagens personalizadas e é gerida pela classe Interface.

# Mensagens
São utilizadas as seguintes mensagens para a comunicação:
* **global_commands**
  * Utilizada para enviar as velocidades dos motores dos robôs da estratégia para os robôs físicos ou _Simulator_.
* **global_state**
  * Utilizada para enviar o estado do jogo (posição e orientação dos robôs e da bola) do _Vision_ ou _Simulator_ para a estratégia e o _Viewer_.
* **global_debug**
  * Utilizada para enviar informações de _debug_ (como posição desejada e caminho) da estratégia para o _Viewer_.

Cada uma dessas mensagens globais possui outras mensagens, que se iniciam pelas letras 'c', 's' ou 'd' para indicar por qual mensagem global são utilizadas.

## Observação
Algumas variáveis vetoriais possuem tamanho definido (exemplo: `d_pose[3] step_poses` em _global_debug.msg_) enquanto outras não possuem (exemplo: `d_pose[] poses` em _d_path.msg_).

Para simplificar o código, decidiu-se por utilizar vetores com tamanho definido para todos os vetores cujo tamanho é conhecido (geralmente 3, a quantidade de robôs em cada time). Para esses vetores é possível acessar diretamente cada unidade do vetor por seu índice.

Em vetores cujo tamanho não é definido é preciso adicionar unidades ao vetor utilizando `push_back`.

# Interface
A classe interface possui os seguintes métodos:
* `void createS
end(msg_Type *message, std::string nodeName);`
  * Prepara para enviar uma mensagem, é chamada uma vez.
* `void send();`
  * Envia a mensagem.
* `void createReceive(msg_Type *message, std::string nodeName);`
  * Prepara para receber uma mensagem, é chamada apenas uma vez.
* `void callback(const msg_Type message);`
  * É necessária para receber a mensagem, é chamada pelo método _createReceive_.
* `void receive();`
  * Recebe a mensagem.

A classe interface utiliza _templates_ para ser capaz de receber mensagens de diferentes tipos. O tipo de mensagem é definido durante a criação do objeto, por exemplo `Interface <vss_sdk::global_state> interface;` cria um objeto da classe Interface capaz de enviar ou receber mensagens com o estado do jogo. Deve ser criado um objeto para cada mensagem enviada ou recebida.

# Nós e tópicos
Para cada modulo é criado um nó do ROS e cada mensagem é enviada/recebida em um tópico.

Nomes dos nós:
* simulator;
* viewer;
* vision;
* sample.

Nomes dos tópicos:
* commandsYellow;
* commandsBlue;
* state;
* debugYellow;
* debugBlue.

