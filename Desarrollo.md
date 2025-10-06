## Diseño e Implementación en Codesys:

### Tabla de Verdad:

Para estructurar la lógica de este proyecto no se trabajó desde la intuición, sino a partir de una tabla de verdad. En esta tabla se relacionaron las condiciones de las entradas del sistema (botones de Start y Stop, señal de Error y sensores B1, B2 y B3) con las salidas correspondientes (motor, servos y luces piloto). Esta herramienta permitió definir de forma clara qué debía ocurrir en cada situación: por ejemplo, que al presionar Start, con Stop y Error inactivos, el motor arrancara la banda transportadora, o que la detección de una caja en B1 activara el Servo1 durante cinco segundos.

![Tabla de verda](https://github.com/user-attachments/assets/650581aa-a2b9-4f7d-99b2-315b0dac7302)

Figura 1: Tabla de verdad para la clasificación de cajas.

### Diagrama de renglones LADDER en CODESYS:

El diseño en CODESYS se basó en la tabla de verdad previamente elaborada, en la que se definieron las condiciones de operación de cada sensor y actuador del sistema. A partir de esa base lógica se construyó el programa en lenguaje Ladder, organizando la secuencia en tres bloques principales: clasificación de cajas pequeñas, medianas y grandes, y una sección de control de errores.

En la primera parte se programó la lógica de clasificación de las cajas pequeñas. Al presionar Start y mantener inactivos los estados de Stop y Error, el relé principal activa el motor de la cinta transportadora. Cuando el sensor B1 detecta una caja pequeña, se activa un relé auxiliar y un temporizador TON que mantiene encendido el servo correspondiente durante 5 segundos, desviando la caja hacia su destino.

<img width="1016" height="375" alt="241b3584-7b75-47f5-ab0e-93c3ba6e53c5" src="https://github.com/user-attachments/assets/2de14ccd-90e2-4647-ba3d-a63e87b794ba" />
Figura 1: Lógica de clasificación de cajas pequeñas en CODESYS.

La segunda parte corresponde a la lógica de clasificación de cajas medianas y grandes. Las cajas medianas son detectadas por el sensor B2, y su temporizador principal (TON_0) mantiene el movimiento por 10 segundos antes de activar un segundo temporizador de 5 segundos (TON_3) para la desviación. Por su parte, las cajas grandes, identificadas por el sensor B3, avanzan durante 15 segundos antes de ser desviadas al final de la cinta. Este bloque incluye las condiciones de parada (StopS2 y StopS3) y los relés auxiliares que aseguran el orden de ejecución entre cada tamaño de caja.

<img width="1161" height="401" alt="lad2" src="https://github.com/user-attachments/assets/55df0569-3327-4629-96f0-2ceee2969a6d" />
Figura 2: Lógica de clasificación de cajas medianas y grandes en CODESYS.

Finalmente, se programó un bloque de control de errores. Si los sensores envían una combinación de señales no válida (por ejemplo, activación simultánea de B1, B2 y B3), se activa la bobina de Error, que desenergiza el relé principal y detiene por completo el sistema. Esto evita daños en los actuadores y asegura una respuesta segura ante condiciones imprevistas.

<img width="886" height="181" alt="lad3" src="https://github.com/user-attachments/assets/658213ad-1ab4-461e-b27a-45b3c90fb9df" />
Figura 3: Lógica de detección y manejo de errores en CODESYS.

Debajo de los renglones principales del programa se añadieron varias líneas auxiliares de código en CODESYS, destinadas exclusivamente a controlar el correcto funcionamiento de la animación en el módulo Visualization. Estas líneas no forman parte directa de la lógica de control del sistema, pero permiten sincronizar los indicadores visuales, las luces piloto, los contadores de tiempo y el movimiento de los elementos gráficos de la banda transportadora. Gracias a esta configuración adicional, la visualización muestra una representación fluida y coherente del proceso, facilitando la comprensión y la verificación del comportamiento del sistema durante las pruebas.

Además de la programación en Ladder, se diseñó una interfaz de visualización en CODESYS Visualization que permitió observar el funcionamiento del sistema en tiempo real. En ella se representaron los botones de Start y Stop, los sensores B1, B2 y B3, los servomotores encargados de desviar las cajas y las luces piloto que indican el estado del sistema. Cada componente reacciona dinámicamente a las condiciones del programa: al presionar Start, la banda transportadora se activa y las cajas avanzan hasta que los sensores detectan su tamaño, momento en el cual se ejecutan los temporizadores y se activa el servo correspondiente. Esta visualización sirvió para verificar gráficamente la secuencia de operación, confirmar los tiempos de los temporizadores y garantizar que las transiciones entre cajas pequeñas, medianas y grandes fueran correctas.

Es importante aclarar que, aunque en la visualización los botones B1, B2 y B3 se implementaron como entradas manuales controladas por el usuario, en el montaje físico estas señales provienen de tres sensores reales ubicados a diferentes alturas sobre la banda transportadora. Cada sensor detecta un tipo de caja según su tamaño: el primero para las pequeñas, el segundo para las medianas y el tercero para las grandes. Esta diferencia se mantuvo solo en el entorno virtual por limitaciones del entorno de CODESYS, pero la lógica y el comportamiento del sistema reflejan fielmente la función que los sensores cumplen en el prototipo físico.

<img width="1507" height="740" alt="lad4" src="https://github.com/user-attachments/assets/5989a4e2-d98c-4a3d-a822-720e7c905d49" />
Figura 4: Animación del sistema en CODESYS Visualization.

***
## Implementación en OPENPLC:

Luego de validar la lógica en CODESYS, se realizó la implementación en OpenPLC para llevar la automatización al prototipo físico. El primer paso fue declarar las variables de entrada y salida, asignándoles direcciones dentro del PLC. En esta etapa se incluyeron los sensores de detección de cajas (B1, B2, B3) y las salidas hacia los actuadores y pilotos (P1, P2, P3).

![OPEN2](https://github.com/user-attachments/assets/8996326c-0d12-4d1c-b882-48a9c9a8fb74)

Figura 6: Definición de variables de entrada y salida en OpenPLC.


Con las variables definidas, se trasladó la lógica previamente planteada en la tabla de verdad y en CODESYS hacia el entorno de OpenPLC. El diagrama Ladder mantiene la misma estructura de bloques: un primer renglón dedicado al arranque y paro seguro del motor mediante un relé interno, y las ramas siguientes encargadas de activar los servos según el sensor detectado.

![OPEN1](https://github.com/user-attachments/assets/f6a20c36-9ed6-4d38-b139-e4b19fb3e1a1)
Figura 7: Lógica Ladder implementada en OpenPLC para la clasificación de cajas.


En este diseño, los sensores B1, B2 y B3 activan los temporizadores asociados (Temp1, Temp2 y Temp3), los cuales controlan la duración de cada servo en función del tamaño de la caja. Es importante resaltar que los sensores están negados, por eso en el diagrama se observa que los contactos de B1, B2 y B3 aparecen con negación. Esta configuración garantiza que la señal se interprete de forma correcta en la lógica del PLC.

Para manejar los tiempos de activación, se utilizaron temporizadores del tipo TOF (Timer Off Delay). La razón de esta elección es que el TOF permite detectar el flanco de voltaje y mantener la salida activa durante un tiempo determinado después de que la condición deja de cumplirse. Esto es clave en el sistema porque asegura que el servo se active solo el tiempo necesario para desviar la caja, evitando movimientos innecesarios o prolongados.

La programación en OpenPLC también contempló la interacción con las salidas P1, P2 y P3, que actúan como condiciones adicionales de seguridad para validar la maniobra antes de accionar cada actuador. Estas variables funcionan como “bloqueos lógicos” para asegurar que el sistema responda únicamente a la condición correcta de cada tipo de caja, evitando errores si los sensores llegan a activarse de forma desordenada.

Adicionalmente, se añadió un código de Arduino para complementar el trabajo del PLC, encargándose de controlar el conteo de las cajas y el movimiento de los servomotores. El programa en Arduino utiliza la librería Servo y la librería LiquidCrystal para manejar los motores y mostrar en pantalla el número de cajas pequeñas, medianas, grandes y el total procesado. De esta manera, se combinó el control lógico del PLC con la versatilidad del Arduino para manejar la interfaz y los actuadores.

Finalmente, la implementación en OpenPLC permitió ejecutar la lógica directamente sobre el hardware del prototipo, leyendo sensores físicos y controlando los actuadores en tiempo real. De esta manera, se logró cerrar el ciclo completo de diseño: de la tabla de verdad a la simulación en CODESYS, y de allí a la validación práctica en OpenPLC y Arduino.

***
## Montaje físico:

Para materializar el sistema, se elaboró una maqueta de la cinta transportadora utilizando materiales sencillos y accesibles como madera, listones, palitos de paleta, cinta adhesiva y cartón negro. Estos elementos permitieron recrear la estructura básica de la banda transportadora, sobre la cual se simularon las condiciones del proceso real de clasificación de cajas. El diseño buscó mantener proporciones funcionales, asegurando que los sensores pudieran detectar correctamente el paso de los objetos y que los actuadores tuvieran espacio suficiente para ejecutar los desvíos.

***
![Maqueta](https://github.com/user-attachments/assets/452e61f7-fd2a-41b4-9594-10b0cab332fa)
Figura 8: Maqueta finalizada de la banda transportadora.


Una vez armada la maqueta, se procedió a la integración del cableado físico. Los sensores fueron conectados a las entradas digitales del PLC, mientras que los servomotores y pilotos luminosos se conectaron a las salidas mediante relevos y fuentes de alimentación adecuadas. Se cuidó que las conexiones estuvieran claramente identificadas y organizadas, con el fin de facilitar la validación y evitar interferencias. Además, se incluyeron los botones de Start y Stop junto con el cableado de seguridad, garantizando el control manual del proceso.

Este montaje permitió unir la lógica desarrollada en CODESYS y OpenPLC con un entorno físico real, donde se pudo comprobar que las cajas simuladas en la maqueta eran clasificadas correctamente según el tamaño detectado. El prototipo, aunque construido con materiales básicos, resultó funcional para demostrar la automatización del proceso y permitió validar la solución planteada de manera tangible.

***

![maqueta](https://github.com/user-attachments/assets/53280ea4-b963-47ce-952f-8bafa9633ad9)

Figura 9: Maqueta finalizada con cableado físico integrado para la simulación de la clasificación de cajas.