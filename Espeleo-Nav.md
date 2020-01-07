# Navigation Stack

Esta wiki esta dividida em:

* Configurações do espeleo e do navigation stack
* Como usar

# Configurações

## Requisitos

Para realizar a implementação do Navigation Stack, é necessário primeiramente que o robô atenda a alguns requisitos:

* Aceitar comandos do tipo cmd_vel para alterar as velocidade linear e ângular do robô;
* Possuir sensor capaz de gerar mensagem do tipo [LaserScan](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/LaserScan.html), [PointCloud](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/PointCloud.html) ou [PointCloud2](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/PointCloud2.html);
* Possuir árvore de transformadas dos frames do robô;
* Possuir uma fonte de odometria;



##  Espeleo



Considerando os tópicos citados na seção Requisitos, em alguns pontos, o Espeleo possui mais de uma maneira de executa-los. Devido a isto, o pacote Navigation Stack é implementado com foco na modularidade. Há uma configuração padrão, contendo os sensores mais utilizados, e a possibilidade de utilizar outros sensores.

### Locomoção

A locomoção do Espeleo é realizada pelo pacote [espeleo_locomotion](https://github.com/ITVRoC/espeleo_locomotion). Este pacote utiliza do protocólo KaCanopen para realizar a comunicação com os motores do Espeleo. Apesar de possuir 6 rodas, atualmente o Espeleo está modelado como um robô diferencial. Assim, ele recebe comandos de velocidade através do tópico cmd_vel e os transforma em rpm para os motores (lado esquerdo e direito). Não há outra alternativa para movimentação do robô pelo ROS, que não seja o espeleo_locomotion.

### Sensores de obstaculos

**Ouster LiDar 16 OS1**

Por padrão, o Espeleo utiliza o sensor [Ouster Lidar 16](https://ouster.com/?utm_source=adwords&utm_term=ouster%20lidar&utm_medium=ppc&utm_campaign=Search+-+Brand+-+Other+Countries&hsa_cam=1717443281&hsa_net=adwords&hsa_ver=3&hsa_grp=71037908041&hsa_acc=2543849847&hsa_mt=p&hsa_tgt=kwd-417874209107&hsa_kw=ouster%20lidar&hsa_ad=337284145807&hsa_src=g&gclid=EAIaIQobChMIvJTk257v5gIVgQ6RCh2emAUxEAAYASAAEgJqufD_BwE). Este LiDar permite o mapeamento de pontos através de 16 canais com resoluções de 512, 1024, ou 2048, além de possuir ângulo vertical de 33.2º (16.6º para cima e 16.6º para baixo). No ROS, este lidar utiliza da mensagem PointCloud2.

Para utilizar o Ouster 16 Os1 no ROS, basta seguir [este tutorial](https://github.com/ITVRoC/general-wiki/wiki/Rodar-o-LiDAR-OUSTER-16-no-ROS#rodando-o-pacote).

**Velodyne**

Outro sensor que pode ser usado no Espeleo é o Velodyne VLP-16. Este aparelho também possui 16 canais, porém tem apenas 30º de angulação vertical (16.6º para cima e 16.6º para baixo). No ROS, este lidar utiliza da mensagem PointCloud2.

Para utilizar o Velodyne no ROS, basta seguir [este tutorial](https://wiki.ros.org/velodyne).

Outras alternativas que podem ser utilizadas são câmeras estereo. Estas câmeras conseguem produzir mensagens do tipo PointCloud2 porém possuém um campo de visão horizontal baixo. Exemplos:

* Intel RealSense d435i;
* ZED;
* ZED mini;

[Comparativo entre câmeras estereo](https://github.com/ITVRoC/general-wiki/wiki/Comparativo-C%C3%A2meras-Stereo)

**TF do robô**

O Espeleo possui atualmente um launch que começa a publicar dados de transformada sempre que o robô é inicializado. Este launch inicial considera apenas o sensor Ouster OS1 16. Caso for utilizar outro sensor, é mecessário adapatar sua transformada para o frame de referência do robô de acordo com a sua localização física. As transformadas padrão podem ser vistas nas imagens abaixo:

![image](https://user-images.githubusercontent.com/44469467/71896432-90760180-3132-11ea-8560-19e5ae274a08.png)
![image](https://user-images.githubusercontent.com/44469467/71896471-a683c200-3132-11ea-9c11-37a6d94b0153.png)


**Odometria**

Atualmente é possível utilizar três formas para calcular a odometria do robô, sendo um modo através do método de Dead-Reckoning (Cálculo da odometria através da velocidade da rodas), implementado através de um script do pacote espeleo_locomotion. Este script utiliza de dados das velocidades das rodas e trata o robô como diferencial para estimar sua odometria. 

Outra alternativa é o uso da câmera Intel RealSense Tracking T265. Esta câmera é utilizada para realizar a odometria através de dados visuais e IMU. A odometria visual também pode ser utilizada com o auxílio de uma câmera stereo e o pacote Viso2.


