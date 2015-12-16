# Articulation 2
Esta articulación realiza un movimiento axial. El conjunto se compone de trece piezas distintas: 
* [Cuerpo A](https://github.com/bqlabs/Thor/wiki/Articulation-2#cuerpo-a)
* [Tapa fija del cuerpo A](https://github.com/bqlabs/Thor/wiki/Articulation-2#tapa-fija-del-cuerpo-a)
* [Cobertura del cuerpo A](https://github.com/bqlabs/Thor/wiki/Articulation-2#cobertura-del-cuerpo-a)
* [Ventana del cuerpo A](https://github.com/bqlabs/Thor/wiki/Articulation-2#ventana-del-cuerpo-a)
* [Cuerpo B](https://github.com/bqlabs/Thor/wiki/Articulation-2#cuerpo-b)
* [Cobertura del cuerpo B](https://github.com/bqlabs/Thor/wiki/Articulation-2#cobertura-del-cuerpo-b)
* [Ventana del cuerpo B](https://github.com/bqlabs/Thor/wiki/Articulation-2#ventana-del-cuerpo-b)
* [Pieza de unión](https://github.com/bqlabs/Thor/wiki/Articulation-2#pieza-de-unión)
* [Piñón del motor](https://github.com/bqlabs/Thor/wiki/Articulation-2#piñón-del-motor)
* [Tensores y poleas](https://github.com/bqlabs/Thor/wiki/Articulation-2#tensores-y-poleas)

![Articulation 1 - General view](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art1-general.png)

## Cuerpo A
Esta pieza es la que recibe el movimiento del motor de la segunda articulación. Su función es alojar la correa que transmite el movimiento del motor de la tercera articulación, servir de tensor para ella y, junto al cuerpo B, establecer los puntos de apoyo para el eje de la tercera articulación.

| Vista Perspectiva        | Vista Perfil           |
| ------------- | ------------- |
| ![Art2BodyA - General View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art2BodyA-general.png)      | ![Art2BodyA - Side View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art2BodyA-side.png)   |

La geometría de la pieza permite reducir el peso de ésta sin afectar a la integridad estructural del conjunto. 
En la parte inferior de la pieza se ha diseñado un engranaje interior, que engrana con el piñón del motor de esta articulación. La relación de transmisión es de 5 y al igual que el sistema de transmisión de la base, los engranajes son helicoidales para lograr una transmisión más potente. Es necesario el uso de esta reductora porque pese a que el motor de esta articulación ya cuenta con su propia reductora, el par que tendrá que soportar en el peor escenario (brazo totalmente extendido horizontalmente) hace necesaria la aplicación de una reductora adicional. 
En el centro de rotación de la pieza se ha diseñado un saliente de geometría tronco-cónica con un alojamiento para introducir un rodamiento 625ZZ, que servirá para mantener en su sitio la varilla que hará de eje de la segunda articulación. En la parte central de la pieza se ha diseñado un resalto que sirve para alojar las cabezas de los tornillos que fijan el cuerpo A a la pieza de unión. Existen cuatro agujeros pasantes con alojamiento para las cabezas de los cuatro tornillos de cabeza cilíndrica que anclarán la pieza de unión al cuerpo A. 
En la parte superior del resalto se han diseñado unas correderas de cola de milano, que harán de guía de los tensores de la correa de la tercera articulación. Para variar la distancia de los tensores se ha realizado una abertura cilíndrica en el lateral de la pieza por el que se introducirá la llave allen. En la parte superior de la pieza se ha diseñado una abertura con unos anclajes, donde irá situada la pieza de la ventana del cuerpo A. Esta abertura permitirá ajustar la correa de la tercera articulación en el montaje. Además, en la parte superior se ha diseñado un punto de anclaje para la tapa móvil del cuerpo A. Este punto de anclaje cuenta con un agujero ciego de 3 mm de diámetro y un alojamiento para una tuerca de métrica 3. 
Por último, en la parte central se han situado unos puntos de apoyo para la tapa móvil. Estos puntos de apoyo han sido diseñados para que formen un ángulo de 45º con respecto a la pared de la pieza, de esta manera pueden ser impresos sin necesidad de soportes.

## Tapa fija del cuerpo A
La función de esta pieza es ocultar el interior del cuerpo A correspondiente a la zona del engranaje interior.

| Vista Perspectiva        | Vista Perfil           |
| ------------- | ------------- |
| ![Art2BodyACover1 - General View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art2BodyACover1-general.png)      | ![Art2BodyACover1 - Side View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art2BodyACover1-side.png)   |

Es una pieza fija porque es una manera sencilla de ocultar el interior de la pieza sin perjudicar el movimiento del piñón.
Se han diseñado cuatro agujeros pasantes de 3 mm de diámetro para anclar la tapa a la pieza del cuerpo de la primera articulación utilizando tres tornillos de métrica 3.
Además se ha diseñado una abertura en la parte inferior para el paso del piñón del motor.

## Cobertura del cuerpo A
Esta pieza oculta la parte del interior del cuerpo A que no cubre la tapa fija.

| Vista Perspectiva        | Vista Perfil           |
| ------------- | ------------- |
| ![Art2BodyACover2 - General View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art2BodyACover2-general.png)      | ![Art2BodyACover2 - Side View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art2BodyACover2-side.png)   |

Esta pieza cuenta con cinco agujeros pasantes de 3 mm de diámetro situados en la parte superior y en los laterales. El agujero superior fija la tapa directamente al cuerpo A. Los otros cuatro agujeros laterales conectan la pieza de la unión con el cuerpo A. 
Además tiene un agujero pasante de 85 mm de diámetro, que sirve para que la polea de la tercera articulación entre en el conjunto.

## Ventana del cuerpo A
Esta pieza cierra la parte externa de la pieza del cuerpo A y establece el otro punto de apoyo necesario para el eje de la tercera articulación.

| Vista Perspectiva        | Vista Perfil           |
| ------------- | ------------- |
| ![Art2BodyAWindow - General View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art2BodyAWindow-general.png)      | ![Art2BodyAWindow - Side View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art2BodyAWindow-side.png)   |

En el lateral interior se ha diseñado un saliente de geometría tronco-cónica con un alojamiento para introducir un rodamiento 625ZZ que asegurará el eje de giro de la tercera articulación.
Para el anclaje, la pieza cuenta con tres agujeros pasantes de 3 mm de diámetro y alojamiento para las cabezas cilíndricas en el lateral exterior de la pieza, por los que se introducirán tres tornillos de métrica 3.

## Cuerpo B
La función de esta pieza es guiar el cableado de las articulaciones superiores, dotar de mayor estabilidad a la segunda articulación y servir de punto de apoyo para el eje de la tercera articulación.

| Vista Perspectiva        | Vista Perfil           |
| ------------- | ------------- |
| ![Art2BodyB - General View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art2BodyB-general.png)      | ![Art2BodyB - Side View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art2BodyB-side.png)   |

Como puede observarse, esta pieza tiene una geometría muy similar a la del cuerpo A.
Tanto en la parte superior como en la parte inferior se ha diseñado un saliente, centrado en el eje de giro, de geometría tronco-cónica con un alojamiento para introducir un rodamiento 625ZZ.
En la parte inferior se ha diseñado una abertura en forma de media luna, que permite el acceso al anclaje de los muelles durante el montaje. Para fijar la tapa en esta pieza se han diseñado tres puntos de anclaje con un agujero pasante de 3 mm de diámetro y un alojamiento para tres tuercas de métrica 3.
Además, se han diseñado en el interior de la pieza unas guías por donde se introducirá el cableado para que éste no se enrede ni quede atascado.

## Cobertura Cuerpo B
Esta pieza tapa la cara interna de la pieza del cuerpo B, ocultando el cableado y evitando posibles atrapamientos de dedos durante el movimiento de la articulación.

| Vista Perspectiva        | Vista Perfil           |
| ------------- | ------------- |
| ![Art2BodyBCover - General View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art2BodyBCover-general.png)      | ![Art2BodyBCover - Side View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art2BodyBCover-side.png)   |

La forma de esta pieza permite que pueda ser encajada en la del cuerpo B.
Posee dos agujeros pasantes de 60 mm de diámetro tanto en la parte superior como en la inferior, cuya función es el paso del cableado.
Para la fijación de esta pieza en la del cuerpo B se han diseñado 6 agujeros pasante de 3 mm de diámetro, de los cuales el superior y el inferior tienen un rebaje que permite alojar la cabeza cilíndrica del tornillo. La tapa se fija de manera directa con 2 tornillos de métrica 3 introducidos en los agujeros superior e inferior. Además, la tapa se fija mediante los cuatro agujeros centrales, por donde pasan cuatro tornillos de métrica 3 desde el cuerpo A hasta la pieza de unión.

## Ventana Cuerpo B
Esta pieza cierra la parte externa de la pieza del cuerpo B, evitando que se vea el interior de la misma.

| Vista Perspectiva        | Vista Perfil           |
| ------------- | ------------- |
| ![Art2BodyBWindow - General View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art2BodyBWindow-general.png)      | ![Art2BodyBWindow - Side View](https://github.com/bqlabs/Thor/blob/developer/doc/images/Art2BodyBWindow-side.png)   |

La forma de esta pieza permite que pueda ser encajada en la del cuerpo B. Posee tres agujeros pasantes de 3 mm de diámetro con rebaje en el lateral exterior para el paso del tornillo de métrica 3 y el alojamiento de la cabeza cilíndrica.