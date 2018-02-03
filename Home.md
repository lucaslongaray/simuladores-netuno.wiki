# **Welcome to the simuladores-netuno wiki!**

Este pacote contém o conjunto de simuladores robóticos subaquáticos utilizados no projeto Netuno - NAUTEC (C3-FURG). Foi realizado a integração dos simuladores [UWSim](http://www.irs.uji.es/uwsim/), [UUV Simulator](https://github.com/uuvsimulator/uuv_simulator/wiki) ([Gazebo](http://gazebosim.org/)) e o simulador de sonar [GPU Sonar Simulator](https://github.com/romulogcerqueira/sonar_simulation-buildconf). Roda no sistema operacional Ubuntu com o framework [ROS](wiki.ros.org).

Este conjunto foi desenvolvido para se obter:
* Simulação física realista do robô na água (Gazebo)
* Simulação óptica realista do ambiente subaquático (UWSim)

Bem como a simulação dos sensores:
* Sonar FLS
* Câmera
* DVL
* IMU
* Magnetômetro
* USBL
* Manômetro

# **Instalação**

Primeiramente, siga as instruções na página de instalação do [ROS Indigo](http://wiki.ros.org/indigo/Installation/Ubuntu) para o Ubuntu 14.04 LTS, ou [ROS Kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu) para o Ubuntu 16.04 LTS. É recomendado a instalação completa para _desktop_.

Após a instalação, certifique-se de [configurar seu ambiente ROS e criar seu ROS _Workspace_](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment).

Os próximos passos são instalar UWSim e UUV Simulator.

### UWSim no Ubuntu 14 (ROS Indigo)

Em uma aba do terminal, execute o comando abaixo para instalar o UWSim.

`sudo apt-get install ros-indigo-uwsim`

### UWSim no Ubuntu 16 (ROS Kinetic)

Siga a série de comandos abaixo para realizar a instalação do UWSim. Este primeiro comando vai instalar as bibliotecas do UWSim:

`sudo apt-get install ros-kinetic-uwsim-bullet ros-kinetic-uwsim-osgocean ros-kinetic-uwsim-osgbullet ros-kinetic-uwsim-osgworks`

Caso seu diretório do _workspace_ não seja `~/catkin_ws`, substitua pelo nome de seu _workspace_. Faça o download do repositório oficial do UWSim:

`cd ~/catkin_ws/src`

`git clone https://github.com/uji-ros-pkg/underwater_simulation.git`

Por fim, instale algumas dependências e compile o código do simulador:

`cd ~/catkin_ws`

`rosdep install --from-paths src --ignore-src --rosdistro kinetic -y`

`catkin_make install`

### Testar a instalação do UWSim

Para verificar se o UWSim está funcionando, insira `roscore` em um aba do terminal. E em outra aba insira `rosrun uwsim uwsim`.

Se estiver tudo certo e por ser a primeira vez inicializando o simulador, você receberá a seguinte mensagem:

> The UWSim data directory (~/.uwsim/data) does not exist. We need to download ~300Mb of data and place it under ~/.uwsim/data. Note this is required to run UWSim.

Certifique-se de responder com `Y` para baixar os arquivos necessários para rodar o UWSim. Após, encerre o simulador para continuar a instalação dos outros simuladores.

> **Possível problema:** caso você receba a mensagem `[rospack] Error: package 'uwsim' not found`, seu _workspace_ não foi configurado completamente. Provavelmente, não foi adicionada a linha `source $HOME/catkin_ws/devel/setup.bash` no seu arquivo `~/.bashrc`. Adicione-a e após salvar as mudanças, lembre-se de reabrir o terminal ou digitar `source ~/.bashrc` para aplicar as mudanças.

### UUV Simulator

Este pacote contém arquivos complementares para UUV Simulator se comunicar com os outros simuladores, é necessário que, primeiramente, sejam seguidas as instruções de instalação referentes à versão do ROS que você tenha instalado, na página [UUV Simulator Wiki](https://github.com/uuvsimulator/uuv_simulator/wiki).
* Se você tiver o ROS Indigo, é preciso instalar o Gazebo antes de seguir o tutorial de instalação do UUV Simulator. Para instalação do Gazebo, siga as instruções alternativas de instalação _step-by-step_ do simulador [Gazebo ver7.0](http://gazebosim.org/tutorials?cat=install&tut=install_ubuntu&ver=7.0).

### Outras dependências

O pacote _gpu_sonar_simulator_ pode exigir o pacote qt-build do ROS. Então certifique-se de instalar o pacote [qt-Ros](https://github.com/stonier/qt_ros) no seu _workspace_ antes de mesclar os arquivos deste repositório.

Finalmente, mescle os arquivos de [simuladores-netuno](https://github.com/lucaslongaray/simuladores-netuno) nos devidos diretorios de seu _workspace_ do ROS. E compile no terminal com `catkin_make`.

## Instalação dos cenários
É necessário instalar os arquivos de cenários em diretórios específicos para cada simulador, pois cada simulador simula o seu próprio ambiente com cenários iguais. Os cenários podem ser copiados manualmente para os devidos destinos ou, também pode-se modificar o _CMakeList.txt_ de cada pacote para que os arquivos sejam copiados automaticamente.

### UWSim
Devem ser copiados os arquivos da pasta `underwater_vehicle_dynamics/data` para o diretório `~/.uwsim/data`, o qual contém os arquivos de cenas a serem carregadas no UWSim.

### Gazebo (UUV Simulator)
O arquivo `uuv_simulator/uuv_descriptions/worlds/yacht-scene.world` referente ao cenário do Gazebo, precisa ser copiado para `/usr/share/gazebo-7/worlds` (o nome da pasta pode variar de acordo com a versão do Gazebo instalada). Este cenário carrega os modelos `uuv_simulator/uuv_descriptions/world_models/yacht_ocean` e `uuv_simulator/uuv_descriptions/world_models/yacht_scene` que precisam ser copiados para o diretório `~/.gazebo/models`.

É comum o simulador Gazebo demorar a abrir pela primeia vez, pois é necessário fazer o download de alguns _models_.

## **Exemplo de uso**

### Para controle manual do robô com um _joystick_

Inicie o **Gazebo** com o cenário **Yacht** inserindo a seguinte linha de comando no terminal:

`roslaunch uuv_descriptions yacht.launch`

Em outra aba do terminal, carregue o robô **RexROV** para o ambiente:

`roslaunch uuv_gazebo rexrov_manipulation.launch`

A partir deste momento, caso seja de interesse, podem ser inicializados os simuladores UWSim e de Sonar.

Para inicializar o **UWSim**, em uma nova aba insira a linha de comando:

`roslaunch underwater_vehicle_dynamics UWSim_g500_dynamics.launch`

Para inicializar o **simulador de sonar**, insira a linha de comando:

`roslaunch gpu_sonar_simulation gpu_sonar_simulation`

### Para controle automático do robô

Inicie o Gazebo e o robô com o comando:

`roslaunch uuv_tutorials dp_controller_demo.launch`

Este comando irá iniciar o simulador com o robô, e o controla automaticamente ao carregar o arquivo `uuv_simulator/uuv_control/uuv_control_utils/launch/send_yacht_waypoints.launch` configurado com uma série de pontos definidos por `uuv_simulator/uuv_control/uuv_control_utils/config/yacht_waypoints.yaml` 

Os simuladores UWSim e de sonar podem ser iniciados da mesma forma explicada anteriormente. 
