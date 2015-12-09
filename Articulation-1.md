# Articulation 1
Esta articulación realiza un movimiento radial. El conjunto se compone de cinco piezas distintas: 
* [Anclaje del motor](https://github.com/bqlabs/Thor/wiki/Articulation-1#anclaje-del-motor)
* [Piñón del motor y plato de engranajes](https://github.com/bqlabs/Thor/wiki/Articulation-1#pi%C3%B1on-del-motor-y-plato-de-engranajes)
* [Anclaje del cuerpo](https://github.com/bqlabs/Thor/wiki/Articulation-1#anclaje-del-cuerpo)
* [Cuerpo de la articulación](https://github.com/bqlabs/Thor/wiki/Articulation-1#cuerpo-de-la-articulaci%C3%B3n)

![Base - General view](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art1-general.png)

## Anclaje del motor
Esta pieza sujeta a una pared lateral de la pieza de la base el motor que transmite el movimiento a la primera articulación.

| Vista Perspectiva        | Vista Planta           |
| ------------- | ------------- |
| ![Art1MotorFix - General View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art1MotorFix-general.png)      | ![Art1MotorFix - Top View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art1MotorFix-top.png)   |

En el diseño de esta pieza, al igual que la posición de los puntos de anclaje en la pieza de la base, se ha tenido en cuenta la dirección de la fuerza que el plato de engranajes hace sobre el piñón del motor. 
La pieza cuenta con 6 agujeros pasantes destinados al anclaje, todos ellos de 3 mm de diámetro. Cuatro de los agujeros se utilizan para fijar el motor paso a paso utilizando cuatro tornillos de métrica 3. Los otros dos agujeros se utilizan para fijar la pieza del anclaje a la pieza de la base mediante dos tornillos de métrica 3. La pieza cuenta con un séptimo agujero pasante de 32 mm de diámetro que permite el paso del eje del motor a través de la pieza.

## Piñon del motor y plato de engranajes
Para la transmisión del movimiento del motor a la primera articulación se ha elegido un método de transmisión directa por engranajes. Debido al diseño, la componente vertical de la fuerza debida al peso del brazo es absorbida por el rodamiento. Por lo que el motor solo tendrá que soportar las fuerzas derivadas de las inercias provocadas por movimientos de giro. Dado que las fuerzas provocadas por las inercias pueden llegar a ser elevadas, se ha decidido implementar una reductora en la transmisión del movimiento. El piñón cuenta con 10 dientes de módulo 2 mientras que el plato de engranajes cuenta con 50 dientes con el mismo módulo, por lo que la relación de transmisión es de 5. Para lograr una mejor transmisión, se han diseñado engranajes helicoidales en lugar de rectos. De esta manera se aumenta la superficie de contacto entre ambos engranajes y son capaces de transmitir más potencia.

| Vista Perspectiva        | Vista Planta Inferior           |
| ------------- | ------------- |
| ![Art1MotorGear - General View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art1GearMotor-general.png)      | ![Art1MotorGear - Bot View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art1GearMotor-bot.png)   |

El piñón del motor cuenta con un agujero pasante de 5 mm de diámetro solidario al eje vertical, destinado a alojar el eje del motor. Además para anclar el piñón al eje del motor, la pieza cuenta con otro agujero pasante de 3 mm de diámetro situado en un lateral del cilindro de la base y un alojamiento para una tuerca de métrica 3.

| Vista Perspectiva        | Vista Perfil           |
| ------------- | ------------- |
| ![Art1Bot - General View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art1Bot-general.png)      | ![Art1Bot - Side View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art1Bot-lat.png)   |

El plato de engranajes es solidaria al resto de la articulación. Cuenta con un agujero pasante de 50 mm de diámetro para el paso del cableado. Además cuenta con tres agujeros pasantes de 3 mm de diámetro y alojamientos para tres tuercas de métrica 3 que se utilizarán para unir esta pieza a la superior utilizando tres tornillos y tres tuercas
de métrica 3. La parte superior de la pieza está diseñada para que encaje en anillo interior del rodamiento. En la parte inferior del engranaje se ha realizado un rebaje para que no quede deformado cuando sea impreso.

## Anclaje del cuerpo
La función de esta pieza es conectar el plato de engranajes a la pieza del cuerpo, de tal manera que el movimiento pueda ser transmitido.

| Vista Perspectiva        | Vista Perfil           |
| ------------- | ------------- |
| ![Art1Top - General View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art1Top-general.png)      | ![Art1Top - Side View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art1Top-lat.png)   |

Su diseño permite que la parte inferior de la pieza encaje en el anillo interior del rodamiento. El anclaje con la pieza del plato de engranajes se realiza utilizando tres tornillos de métrica 3, que se insertan por los agujeros pasantes de esta pieza, quedando alojados dentro de ésta gracias al rebaje de la parte superior del agujero. Para anclar la pieza del cuerpo a ésta, se han diseñado cuatro puntos de anclaje en forma de salientes. Cada uno de los salientes cuenta con un alojamiento para una tuerca de métrica 3 y un agujero pasante de 3 mm de diámetro.

| Vista Perspectiva 1       | Vista Perspectiva 2           |
| ------------- | ------------- |
| ![Art1Body - General View 1](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art1Body-transp.png)      | ![Art1Body - General View 2](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art1Body-transp2.png)   |

## Cuerpo de la articulación
El cuerpo de la primera articulación tiene la función de alojar los motores de la segunda y tercera articulación, así como definir el eje de giro de la segunda articulación.

Esta pieza se ancla a la anterior haciendo coincidir la geometría de los anclajes con la geometría interior de la pieza e introduciendo 4 tornillos de métrica 3 en los agujeros pasantes dispuestos para ello. 
En uno de los laterales se anclan los motores, para ello existen ocho agujeros pasantes de 3 mm de diámetro para el paso de los tornillos de métrica 3 y 2 agujeros pasantes de 24 mm de diámetro para el paso de los ejes de los motores. Además, para poder insertar el motor de la segunda articulación se han realizado unos recortes en la pieza para que éste pueda ser montado sin complicaciones. 
En el otro lateral se ha diseñado un orificio para el paso del cableado en forma de media luna. Se ha diseñado un saliente de geometría tronco-cónica con un alojamiento para alojar un rodamiento 625ZZ de 16 mm de diámetro exterior. Además, en este saliente se han realizado dos orificios para alojar dos tornillos de métrica 3 de cabeza cilíndrica. La función de cada uno de estos tornillos es fijar uno de los extremos del muelle de la segunda articulación.
