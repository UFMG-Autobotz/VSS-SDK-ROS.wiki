# Dependências
[Dependências do VSS-SDK original](https://sirlab.github.io/VSS-SDK/install.html)
* ROS (Utilizado por todos os módulos para comunicação);
* Boost;
* OpenCV;
* Qt4 (O ROS não é compatível com Qt5);
* Bullet physics;
* Glut e OpenGL;
* SQLite.

# Vision
## Bibliotecas usadas
* OpenCV: Visão computacional;
* Qt4: Interface gráfica;
* SQLite: Salvar calibrações;

## Observações
* Para a utilizaçao do Qt sera usado o comando `roscreate-qt-pkg` para a criação do package (ainda não testado).

# Viewer
## Bibliotecas usadas
* Boost: Arg parser;
* OpenGL e Glut: Exibição dos robôs em 3D;


# Simulator
## Bibliotecas usadas
* Boost: Arg parser;
* Bullet physics: Física do simulador;
* OpenGL e Glut: Utilizado pelo GLDebugDrawer (Verificar o que ele faz e porque esta no Simulator e não no Viewer);

## Observações
* É utilizada uma modificaçao do Bullet physics (codigo dentro da pasta bullet em Simulator):
  * dqdqd