## Diseño e Implementación en Codesys:

Para estructurar la lógica de este proyecto no se trabajó desde la intuición, sino a partir de una tabla de verdad. En esta tabla se relacionaron las condiciones de las entradas del sistema (botones de Start y Stop, señal de Error y sensores B1, B2 y B3) con las salidas correspondientes (motor, servos y luces piloto). Esta herramienta permitió definir de forma clara qué debía ocurrir en cada situación: por ejemplo, que al presionar Start, con Stop y Error inactivos, el motor arrancara la banda transportadora, o que la detección de una caja en B1 activara el Servo1 durante cinco segundos.

![Imagen de WhatsApp 2025-10-02 a las 17 08 55_dc14c1a4](https://github.com/user-attachments/assets/abd51bdf-a868-4c6e-aebb-7deba59dbe24)

Figura 1: Tabla de verdad para la clasificación de cajas.


La tabla se convirtió en la base para el desarrollo en CODESYS. Cada fila de la tabla se tradujo en renglones Ladder con contactos, bobinas y temporizadores. El primer bloque corresponde al arranque y paro seguro: el botón de Start energiza el motor y un relé interno mantiene el enclavamiento, mientras que Stop o Error abren el circuito y lo desactivan.

<img width="1275" height="466" alt="1" src="https://github.com/user-attachments/assets/befb4c80-9147-4112-adef-beb53861c9a1" />
Figura 2: Bloque Ladder para arranque y paro del motor.


En la parte de clasificación, los sensores B1, B2 y B3 habilitan secuencias distintas. Cuando B1 se activa, se dispara un temporizador TOF de 5 segundos, que mantiene operativo el Servo1 hasta completar el desvío. De forma similar, B2 acciona un TOF de 10 segundos para el Servo2, y B3 un TOF de 15 segundos para el Servo3. Cada servo tiene asociado un final de carrera (StopS1, StopS2, StopS3) que confirma la maniobra y libera el sistema para la siguiente detección.

<img width="1280" height="492" alt="2" src="https://github.com/user-attachments/assets/8e0e8322-7d0c-4e42-a3c1-f5cb40960ac2" />
Figura 3: Bloques Ladder para la detección de cajas y activación de servos con temporizadores.


Los tiempos configurados en los temporizadores TOF (5s para Servo1, 10s para Servo2 y 15s para Servo3) no fueron valores arbitrarios, sino que se definieron con base en el comportamiento físico esperado del prototipo. Cada servo requiere un intervalo específico para completar el movimiento de desvío de la caja y regresar a su posición inicial sin interferir con el flujo de la banda transportadora. Los 5 segundos asignados al Servo1 son suficientes para desviar cajas pequeñas, mientras que el Servo2 y el Servo3, encargados de cajas medianas y grandes, requieren más tiempo de actuación para asegurar la maniobra completa. Estos tiempos fueron validados primero en simulación en CODESYS y luego ajustados en las pruebas del prototipo físico, garantizando que la lógica del Ladder representara fielmente las necesidades reales del proceso.

Finalmente, se implementó un renglón de control de errores que evalúa combinaciones inválidas de sensores y activa la bobina de Error. Esto apaga inmediatamente el motor y enciende el piloto de alarma H4, garantizando seguridad en caso de condiciones anómalas.

<img width="1238" height="156" alt="3" src="https://github.com/user-attachments/assets/100a5164-d076-4905-b27d-70f9bca96e0f" />
Figura 4: Renglón Ladder para el control de errores y activación de la alarma.


Además del Ladder, se diseñó una animación en el módulo Visualization de CODESYS, donde se representaron la banda transportadora, los sensores, los actuadores y las luces piloto en tiempo real. Esta animación permitió validar visualmente la secuencia del proceso, mostrando cómo las cajas son detectadas y desviadas según su tamaño, al mismo tiempo que se controlaba el arranque, paro y estado de error.

![Imagen de WhatsApp 2025-10-04 a las 11 20 49_2da9dfb9](https://github.com/user-attachments/assets/424397d1-5295-41a7-bbc1-ad16a56f014f)
Figura 5: Animación del sistema en CODESYS Visualization.

***
## Implementación en OPENPLC:

Luego de validar la lógica en CODESYS, se realizó la implementación en OpenPLC para llevar la automatización al prototipo físico. El primer paso fue declarar las variables de entrada y salida, asignándoles direcciones dentro del PLC. En esta etapa se incluyeron los sensores de detección de cajas (B1, B2, B3) y las salidas hacia los actuadores y pilotos (P1, P2, P3).

![OPEN2](https://github.com/user-attachments/assets/8996326c-0d12-4d1c-b882-48a9c9a8fb74)

Figura 6: Definición de variables de entrada y salida en OpenPLC.


Con las variables definidas, se trasladó la lógica previamente planteada en la tabla de verdad y en CODESYS hacia el entorno de OpenPLC. El diagrama Ladder mantiene la misma estructura de bloques: un primer renglón dedicado al arranque y paro seguro del motor mediante un relé interno, y las ramas siguientes encargadas de activar los servos según el sensor detectado.

![OPEN1](https://github.com/user-attachments/assets/f6a20c36-9ed6-4d38-b139-e4b19fb3e1a1)
Figura 7: Lógica Ladder implementada en OpenPLC para la clasificación de cajas.


En este diseño, los sensores B1, B2 y B3 activan los temporizadores asociados (Temp1, Temp2 y Temp3), los cuales controlan la duración de cada servo en función del tamaño de la caja. La programación en OpenPLC también contempló la interacción con las salidas P1, P2 y P3, que actúan como condiciones adicionales de seguridad para validar la maniobra antes de accionar cada actuador.

Finalmente, la implementación en OpenPLC permitió ejecutar la lógica directamente sobre el hardware del prototipo, leyendo sensores físicos y controlando los actuadores en tiempo real. De esta manera, se logró cerrar el ciclo completo de diseño: de la tabla de verdad a la simulación en CODESYS, y de allí a la validación práctica en OpenPLC.

***
## Montaje físico:

Para materializar el sistema, se elaboró una maqueta de la cinta transportadora utilizando materiales sencillos y accesibles como madera, listones, palitos de paleta, cinta adhesiva y cartón negro. Estos elementos permitieron recrear la estructura básica de la banda transportadora, sobre la cual se simularon las condiciones del proceso real de clasificación de cajas. El diseño buscó mantener proporciones funcionales, asegurando que los sensores pudieran detectar correctamente el paso de los objetos y que los actuadores tuvieran espacio suficiente para ejecutar los desvíos.

***
![Maqueta](https://github.com/user-attachments/assets/452e61f7-fd2a-41b4-9594-10b0cab332fa)
Figura 8: Maqueta finalizada de la banda transportadora.


Una vez armada la maqueta, se procedió a la integración del cableado físico. Los sensores fueron conectados a las entradas digitales del PLC, mientras que los servomotores y pilotos luminosos se conectaron a las salidas mediante relevos y fuentes de alimentación adecuadas. Se cuidó que las conexiones estuvieran claramente identificadas y organizadas, con el fin de facilitar la validación y evitar interferencias. Además, se incluyeron los botones de Start y Stop junto con el cableado de seguridad, garantizando el control manual del proceso.

Este montaje permitió unir la lógica desarrollada en CODESYS y OpenPLC con un entorno físico real, donde se pudo comprobar que las cajas simuladas en la maqueta eran clasificadas correctamente según el tamaño detectado. El prototipo, aunque construido con materiales básicos, resultó funcional para demostrar la automatización del proceso y permitió validar la solución planteada de manera tangible.

***

![Imagen de WhatsApp 2025-10-05 a las 11 44 25_87a42a07](https://github.com/user-attachments/assets/e43cf60d-af7a-4d16-a09b-90dcc588f7e3)

Figura 9: Maqueta finalizada con cableado físico integrado para la simulación de la clasificación de cajas.