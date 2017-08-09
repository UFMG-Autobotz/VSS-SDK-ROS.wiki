# Dependências
[Dependências do VSS-SDK original](https://sirlab.github.io/VSS-SDK/install.html#dependencies-section)
* ROS (Utilizado por todos os módulos para comunicação);
* Boost;
* OpenCV;
* Qt4 (O ROS não é compatível com Qt5);
* Bullet physics;
* Glut e OpenGL;
* SQLite.

## Instalação das dependências
O [rosdep](http://wiki.ros.org/rosdep) lida com a instalação das bibliotecas necessárias para o funcionamento do pacote, basta utilizar, no terminal, o comando:
```
rosdep install vss_sdk --os=ubuntu:xenial
```
## Dependências utilizadas por cada módulo

### Vision
#### Bibliotecas usadas
* **OpenCV:** Visão computacional;
* **Qt4:** Interface gráfica;
* **SQLite:** Salvar calibrações;

#### Observações
* Para a utilização do Qt será usado o comando `roscreate-qt-pkg` para a criação do pacote (ainda não testado).

### Viewer
#### Bibliotecas usadas
* **Boost:** _Arg parser_;
* **OpenGL e Glut:** Exibição dos robôs em 3D;


### Simulator
#### Bibliotecas usadas
* **Boost:** _Arg parser_;
* **Bullet physics:** Física do simulador;
* **OpenGL e Glut:** Utilizado pelo _GLDebugDrawer_ (Verificar o que ele faz e porque esta no _Simulator_ e não no _Viewer_);

#### Observações
* É utilizada uma modificação do _Bullet physics_ (código dentro da pasta bullet em Simulator):
  * Não é necessário adicionar a biblioteca _Bullet physics_ ao CMakeLists.txt do projeto,os CMAkeLists.txt dos subdiretórios lidam com a adição do _bullet_ como biblioteca (adição de todos os arquivos `.cpp` necessários). É necessário adicionar esses subdiretórios ao CMakeLists.txt do projeto:
  ```cmake
  add_subdirectory(src/Simulator/bullet/BulletCollision)
  add_subdirectory(src/Simulator/bullet/BulletDynamics)
  add_subdirectory(src/Simulator/bullet/LinearMath)
  ```
   * É necessário adicionar os diretórios do _bullet_ à lista de diretórios reconhecidos pelo include:
  ```cmake
  include_directories(include  src/Simulator/bullet)
  ```