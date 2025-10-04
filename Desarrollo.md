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

## Implementación en OPENPLC:


## Montaje físico:

### Maqueta:


### Cableado físico: