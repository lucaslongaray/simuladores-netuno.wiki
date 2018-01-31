# **Welcome to the simuladores-netuno wiki!**

Este pacote contém o conjunto de simuladores robóticos subaquáticos utilizados no projeto Netuno - NAUTEC (C3-FURG). Foi realizado a integração dos simuladores [UWSim](http://www.irs.uji.es/uwsim/), [UUV Simulator](https://github.com/uuvsimulator/uuv_simulator/wiki) ([Gazebo](http://gazebosim.org/)) e o simulador de sonar [GPU Sonar Simulator](https://github.com/romulogcerqueira/sonar_simulation-buildconf). Desenvolvido no Ubuntu 14 com [ROS Indigo](http://wiki.ros.org/indigo/Installation/Ubuntu), pode ou não funcionar com Ubuntu 16.

Este conjunto foi desenvolvido para se obter:
* Simulação física realista do robô na água
* Simulação óptica realista do ambiente subaquático

Bem como a simulação dos sensores:
* Sonar FLS
* Câmera
* DVL
* IMU
* Magnetômetro
* USBL
* Manômetro

# **Instalação**

Primeiramente, siga as instruções na página de instalação do [ROS Indigo](http://wiki.ros.org/indigo/Installation/Ubuntu) no Ubuntu 14 (ou [ROS Kinetic](http://wiki.ros.org/kinetic/Installation) no Ubuntu 16). É recomendado a instalação completa para _desktop_.

Este pacote contém arquivos complementares para UUV Simulator se comunicar com os outros simuladores, é necessário que sejam seguidas as instruções de instalação na página [UUV Simulator Wiki](https://github.com/uuvsimulator/uuv_simulator/wiki).
* Certifique-se de que o simulador Gazebo foi instalado, caso seja necessário siga as instruções de instalação do simulador [Gazebo ver7.0](http://gazebosim.org/tutorials?cat=install&tut=install_ubuntu&ver=7.0).

Finalmente, mescle os arquivos de [simuladores-netuno](https://github.com/lucaslongaray/simuladores-netuno) no seu _workspace_ do ROS. E compile no terminal com `catkin make`.

### Possível problema

O pacote _gpu_sonar_simulator_ pode exigir o pacote qt-build do ROS. Para resolver este problema, certifique-se de instalar o pacote [qt-Ros](https://github.com/stonier/qt_ros) no seu _workspace_.

## Instalação dos cenários

...

## **Exemplo de uso**